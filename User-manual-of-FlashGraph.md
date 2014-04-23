# Introduction
This is a semi-external memory graph engine that stores the adjacency list of a vertex in an SSD array but contains the state of vertices in memory, with the assumption that there are many more edges than vertices in a graph. We hope to demonstrate that such a graph engine can deliver the same performance as in-memory graph engines and can also have a very flexible programming interface. 

It adopts the vertex-centric programming model to express graph algorithms. i.e., a graph algorithm should be expressed from the perspective of vertices. Each vertex acts on its own. They can perform computation as well as interact with other vertices.

A graph algorithm usually progresses in iterations. In each iteration, the graph engine executes a user-defined task on each activated vertex. An iteration ends when there are no more active vertices in the iteration and no vertices have pending requests in the graph engine. An algorithm ends when there aren’t active vertices in the next iteration.

The graph engine has three main classes exposed to users to express graph algorithms:
* _graph_engine_: is the main class that executes users’ graph algorithms and provides facilities for vertices to interact with others and access data from adjacency lists on the SSDs.
* _compute_vertex_: is a base class for users to express their graph algorithms.
* _graph_index_: is a container of user-defined _compute_vertex_.

The graph engine also exposes two main helper classes to access vertices on SSDs:
* _page_vertex_: is an interface class that helps to access vertex information on the page cache.
* _page_byte_array_ and its iterators: _page_byte_array_ represents a byte array in the page cache. Although data in the byte array may be stored across multiple non-contiguous pages, it hides the non-contiguity and exposes vector-like interfaces. Its iterators are exposed to the graph engine users to access edge lists of vertices.

# graph_engine
The graph engine creates its own worker threads to perform user computation. _graph_engine_ has many methods. Some of them are invoked in the user’s thread and others are used in their own worker thread. Below is a list the methods in _graph_engine_, which are useful for users.

## In user’s thread
### Create and destroy
The two static methods in _graph_engine_ should be used to create and destroy a graph engine.
* `static graph_engine *create(int num_threads, int num_nodes, const std::string &graph_file, graph_index *index);`
* `static void destroy(graph_engine *graph);`

### Start an graph application
The three methods below trigger the graph engine to execute the user graph algorithm. They activate vertices for the first iteration to run. Users can start a graph algorithm on the specified vertices (the first method), or on the vertices that satisfy certain criteria (the second method), or on all vertices (the last method).
* `void start(vertex_id_t ids[], int num)`
* `void start(std::shared_ptr<vertex_filter> filter);`
* `void start_all()`

_vertex_filter_ is an interface class, as shown below. _keep()_ takes a _compute_vertex_ and returns a boolean. If it returns true, the vertex will be activated. Otherwise, the vertex is ignored.
`class vertex_filter`
`{`
`public:`
    `virtual bool keep(compute_vertex &v) = 0;`
`};`

### Wait for a graph application to terminate
Once a graph algorithm starts, user graph algorithms are executed inside the graph engine. User thread can call _wait4complete_ to wait for a graph algorithm to complete if it has no other tasks to perform. A graph algorithm completes when there aren’t activated vertices.

## In a vertex program
### Activate vertices
A vertex can activate other vertices during the computation. Once a vertex is activated, the graph engine will perform the task associated with the vertex in the next iteration.
* `void activate_vertices(vertex_id_t ids[], int num)`
* `void activate_vertex(vertex_id_t vertex)`

### Send messages
A vertex can also send messages to other vertices. If a vertex needs to send the same message to many other vertices, it should use multicast instead of point-to-point communication. The message will be processed by the destination vertices at any time during the current iteration. run_on_messages() is invoked once a vertex receives a message. 
* `template<class T> void multicast_msg(vertex_id_t ids[], int num, const T &msg)`
* `template<class T> void send_msg(vertex_id_t dest, T &msg)`

### Access other vertices
A vertex is allowed to access the state of other vertices with _get_vertex_. It only works on a shared-memory machine, so it may be replaced by _request_vertices_() or _request_partial_vertices_() in the future.

# compute_vertex
_compute_vertex_ is the base class for implementing a graph algorithm. Users need to inherit the class and implement three _run_ methods in the class to express their graph algorithms. The graph framework guarantees that these functions aren’t executed on a single vertex in multiple threads simultaneously.

## Three run methods
`void run(graph_engine &graph)`
If a vertex is active in an iteration, the graph engine will execute the method. This method is executed only once on an activated vertex in an iteration. Many graph algorithms can use this method to invoke _request_vertices_() or _request_partial_vertices_() to access the neighbor list of a vertex.

`void run(graph_engine &graph, const page_vertex &vertex)`
If a graph algorithm invokes _request_vertices_() or _request_partial_vertices_(), the graph engine will execute this method in the same iteration when the neighbor list of the requested vertex is ready in the page cache. Each time it is executed, a vertex represented by page_vertex is passed to it. In an iteration, the method is invoked for the same number of times as the number of vertices requested by _request_vertices_() or _request_partial_vertices_() in the iteration.

`void run_on_messages(graph_engine &, const vertex_message *msgs[], int num)`
Whenever a vertex receives messages from other vertices, the graph engine will invoke this method.

## Additional methods
_compute_vertex_ provides some additional methods and these methods should only be invoked in a vertex program.
* `vertex_id_t get_id() const`: the vertex Id
* `vsize_t get_num_edges() const`: the number of edges of a vertex
* `void request_vertices(vertex_id_t ids[], int num)`
A vertex needs to read neighbors of itself or other vertices from SSDs. This method allows a vertex to access the entire vertex information (all edge lists) on SSDs asynchronously. Once the neighbor lists are read from SSDs, a version of run() of the vertex is invoked. 

## Child classes of compute_vertex
_compute_vertex_ has two child classes: _compute_directed_vertex_ and _comptue_ts_vertex_. These two classes can provide users more information and methods to customize the access of vertices on SSD.

_compute_directed_vertex_ provides and maintains the number of in-edges and out-edges in memory and also allows users to request only the in-edge list or only the out-edge list of vertices.
* `vsize_t get_num_in_edges() const;`
* `vsize_t get_num_out_edges() const;`
* `void request_partial_vertices(directed_vertex_request reqs[], int num);`

_compute_ts_vertex_ allows users to request vertices of the specified timestamps and provides an additional method to customize vertex requests to SSDs.
* `void request_partial_vertices(ts_vertex_request reqs[], int num)`

# graph_index
_graph_index_ is an interface class. Its implementation is a container of all _compute_vertex_ in a graph. Currently, it has only one implementation: _NUMA_graph_index_. The implementation splits the list of _compute_vertex_ into multiple partitions and partitions are evenly distributed in NUMA nodes.

_graph_index_ has the following methods:
* `compute_vertex &get_vertex(vertex_id_t id)`
It returns compute_vertex of the specified ID.
* `vertex_id_t get_max_vertex_id() const`
It returns the largest vertex ID of the graph.
* `vertex_id_t get_min_vertex_id() const`
It returns the smallest vertex ID of the graph.
* `size_t get_num_vertices() const`
It returns the number of vertices in the graph.
* `const_iterator begin() const` and `const_iterator end() const`
It returns an iterator that can iterate :w compute_vertex in the graph.

# Additional helper classes
## page_vertex
_page_vertex_ represents a vertex in the page cache. This is a interface class and contains the following methods.
* `size_t get_num_edges(edge_type type) const`
It returns the number of edges of the specified type.
* `page_byte_array::const_iterator<vertex_id_t> get_neigh_begin(edge_type type) const`
It returns an STL compatible iterator to access the edge list of the specified type. The returned iterator points to the beginning of the list. This iterator supports random access and can be used in std::sort().
* `page_byte_array::const_iterator<vertex_id_t> get_neigh_end(edge_type type) const`
It returns the iterator pointing to the end of the list.
* `page_byte_array::seq_const_iterator<vertex_id_t> get_neigh_seq_it(edge_type type, size_t start, size_t end) const`
It returns a Java-style iterator to sequentially access the edge list of the specified type. A user needs to specify the range [start, end) in the list where the iterator accesses.
* `vertex_id_t get_id() const`
It returns the vertex ID.
* `bool is_complete() const`
It indicates whether or not the vertex information in the page cache represents a complete vertex. Users are allowed to access part of a directed vertex and a time-series vertex. For example, users can only access the in-edge list.

## edge_type
_edge_type_ is a enum type and defines four values:
* NONE: no edge
* IN_EDGE: in-edge
* OUT_EDGE: out-edge
* BOTH_EDGES: both in-edge and out-edge

## page_byte_array
_page_byte_array_ represents a byte array in the page cache. This class is to help to access data stored in non-contiguous pages in the page cache. It has two iterators that also help to interpret the data in the byte array.

`page_byte_array::const_iterator<T>` is a STL-compatible read-only iterator. It supports sequential access as well as random access, and overrides ++, +=, ==, != operators.

`page_byte_array::seq_const_iterator<T>` is a Java style iterator. It is much cheaper for sequential access than `page_byte_array::const_iterator<T>`. It has three methods: _has_next_, _next_ and _curr_.
* _has_next_ and _next_ are the same as Java iterator
* _curr_ is to access the current element pointed by the iterator.

# Set up the working environment of FlashGraph
To run on an SSD array, it requires to set up SAFS properly, and load the graph files to SAFS.

## Set up SAFS
Before using SAFS to get the maximal performance of an SSD array, we need to properly configure the system:
* we need to evenly distribute interrupts to all CPU cores;
* we need to use noop I/O scheduler;

Users can run the following two scripts to automate the process.
* conf/set_affinity.sh: disable irqbalance and distribute IRQs to CPU cores evenly.
`sudo conf/set_affinity.sh`
* conf/set_ssds.pl: mount SSDs to the system, set device files correctly, and create conf/data_files.txt, which is used as the configuration file of the root directories by the library.
`sudo conf/set_ssds.pl conf/ssds.txt`

More details of setting up SAFS can be found [here](https://docs.google.com/document/d/1OpsuLZw60MGCZAg4xO-j-1_AEWm3Yc2nqKKu8kXotkA/edit).

## Generate graph files
apps/tools/el2al takes a file of an edge list in the text format and converts it to adjacency lists in the binary format. It generates two binary files: a graph file that contains the adjacency list of vertices and an index file that contains the locations of vertices in the graph file.

el2al [options] adj_list_file index_file edge_list_files (or directories)
*  -u: undirected graph
*  -d delimiter: the delimiter to seperate the input edge list
*  -c: compress the graph (remove duplicated edges)
*  -p: print adjacency list
*  -v: verify the created adjacency list
*  -t type: the type of edge data. Supported type: count, timestamp, 
*  -m: merge multiple edge lists into a single graph. 
*  -w: write the graph to a file

An example:
apps/tools/el2al -w /mnt/nfs1/graph-data/wiki-Vote  /mnt/nfs1/graph-data/wiki-Vote-index /mnt/nfs1/graph-data/wiki-Vote.txt

## Load graph files to SAFS
utils/SAFS-util is a utility program of SAFS. It supports creating, deleting, loading and listing files in SAFS.

SAFS-util conf_file command ...
The supported commands are
	create file_name size: create a file with the specified size
	delete file_name: delete a file
	help: print the help info
	list: list existing files in SAFS
	load file_name [ext_file]: load data to the file
	verify file_name [ext_file]: verify data in the file

Examples:
utils/SAFS-util test/conf/run_graph.txt create wiki-Vote-v3 1M
utils/SAFS-util test/conf/run_graph.txt load wiki-Vote-v3 /mnt/nfs1/graph-data/wiki-Vote-v3

## Configuration file
All graph applications in FlashGraph and SAFS-util require a configuration file. It contains a list of key-value pairs in the following format: key=value. The most important key is root_conf, which specifies the directories where SAFS runs. We can also add many other configurations in the file.

### An example of the configuration file
* RAID_mapping=RAID0
* io_depth=64
* cache_size=4G
* num_nodes=4
* root_conf=conf/data_files.txt
* threads=32
* print_io_stat=
* prof_file=graph.prof
* merge_reqs=