FlashGraph provides a flexible vertex-centric programming interface. In this programming model, each vertex performs user-defined tasks independently and interacts with other vertices as defined by program logic. A vertex affects the state of others by sending messages to them as well as activating them. Notably, FlashGraph allows a vertex to send messages to any vertex in the graph. A vertex can also read the vertex information of any vertex from SSDs as well as the state of any vertex in memory.

A graph algorithm usually progresses in iterations. In each iteration, the graph engine executes a user-defined task on each activated vertex. An iteration ends when there are no more active vertices in the iteration and no vertices have pending requests in the graph engine. An algorithm ends when there aren’t active vertices in the next iteration.

# Vertex program

The most commonly way of implementing a graph algorithm in FlashGraph is to define computation vertices by inheriting the `compute_vertex` class . Users define vertex state and implement three `run` methods in the computation vertices, as shown below. FlashGraph executes the `run` method exactly once for each active vertex in an iteration; the order of execution of this method on vertices is subject to scheduling by FlashGraph. The execution of the `run_on_vertex` and `run_on_message` methods is event-driven. FlashGraph executes `run_on_vertex` when the edge list of a vertex requested by the current vertex is ready in the page cache. FlashGraph executes `run_on_message` if the vertex receives messages from other vertices. The `run_on_message` method may be executed even if a vertex is inactive in an iteration.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~{.cpp}
class compute_vertex
{
  // run only on the vertex state.
  void run(vertex_program &prog);

  // run on the edge list of a vertex
  void run_on_vertex(vertex_program &prog, page_vertex &vertex);

  // process a message.
  void run_on_message(vertex_program &prog, vertex_message &msg);
};
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Given the programming interface, breadth-first search can be simply expressed as the code below. If a vertex has not been visited, it issues a request to read its neighbor list in `run` and activates its neighbors in `run_on_vertex`. In this example, vertices do not need to send messages to one another so we do not need to implement `run_on_message`.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~{.cpp}
class bfs_vertex: public vertex
{
  void run(vertex_program &prog) {
    if (!has_visited) {
      vertex_id_t id = get_id();
      // Request vertex neighbor list from SAFS
      request_vertices(&id, 1);
      set_visited = true;
    }
  }

  void run_on_vertex(vertex_program &prog, page_vertex &vertex) {
    vertex_id_t dest_buf[];
    vertex.read_edges(dest_buf);
    prog.activate_vertices(dest_buf, num_dests);
  }

  void run_on_message(vertex_program &prog, vertex_message &msg) {
  }
};
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# Initialize vertex state

There are two ways of initializing vertex state. Programmers can initialize vertex state in the constructor of the user-defined computation vertex. For simple graph algorithms, this method is enough. However, some complex graph algorithms require to set some vertices to a certain state. FlashGraph provides another mechanism to initialize vertex state.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~{.cpp}
class vertex_initiator
{
public:
    typedef std::shared_ptr<vertex_initiator> ptr;
    virtual void init(compute_vertex &) = 0;
};
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The code below executes the BFS program.

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~{.cpp}
graph_index::ptr index = NUMA_graph_index<bfs_vertex>::create(index_file);
graph_engine::ptr graph = graph_engine::create(graph_file, index, configs);

graph->start(&start_vertex, 1);
graph->wait4complete();
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

