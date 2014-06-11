Although FlashGraph is designed to run on top of a high-speed SSD array, it can also run on magnetic disks and completely in memory. FlashGraph runs much more slowly on magnetic disks than on SSDs. This guide blow walk through the steps of running FlashGraph on a magnetic disk and completely in memory for small graphs. In the following steps, we denote the top FlashGraph directory as FG_TOP and we assume we are in the top directory.

# Step 1: Get the code of FlashGraph
Currently, the only way of getting the code of FlashGraph is to clone from the github repository.

`git clone https://github.com/icoming/FlashGraph.git`

# Step 2: Compile FlashGraph
FlashGraph requires the following libraries: libpthread, libaio, libnuma, librt, Eigen3, boost. Right now, we can run `make` in the top directory to compile all code of FlashGraph.

# Step 3: Get a graph
Many small graphs are publicly available. Stanford's [SNAP](http://snap.stanford.edu/data/) project has a large collection of graphs.

`mkdir flash-graph/data`

`wget http://snap.stanford.edu/data/wiki-Vote.txt.gz flash-graph/data/wiki-Vote.txt.gz`

# Step 4: Construct a graph
Many graphs are stored as edge lists in the text format. FlashGraph provides a tool el2al to convert a file of edge list in the text format to the graph format supported by FlashGraph.

`flash-graph/tools/el2al -w flash-graph/data/wiki-Vote.adj flash-graph/data/wiki-Vote.index flash-graph/data/wiki-Vote.txt`

It creates two files flash-graph/data/wiki-Vote.adj-v3 flash-graph/data/wiki-Vote.index-v3. el2al automatically append "-v3" to the file name specified by users.

# Step 5: Set configuration files
SAFS and FlashGraph require two configuration files: a system config file that sets the parameters of SAFS and FlashGraph; a data config file that specifies the data directory for storing SAFS files.

For the purpose of demonstration, FlashGraph provides run_test.txt and data_files.txt in flash-graph/conf/. The most important parameter in the system config file is _root_conf_, which specifies the location of the data config file. In data_files.txt, users need to specify the directory where SAFS files are stored. Replace FG_TOP in the two configuration files with the location of the top directory of FlashGraph.

# Step 6: Load graph files to SAFS
We need to load graph files to SAFS before we run FlashGraph. We provide a tool called SAFS-util to load a file in the native filesystem to SAFS. The following commands load the graph files for wiki-Vote to SAFS.

`utils/SAFS-util flash-graph/conf/run_test.txt load wiki-Vote-v3 flash-graph/data/wiki-Vote.adj-v3`

`utils/SAFS-util flash-graph/conf/run_test.txt load wiki-Vote-index-v3 flash-graph/data/wiki-Vote.index-v3`

# Step 7: Run graph algorithms
The command below demonstrates to run BFS on wiki-Vote.

`flash-graph/graph-bfs/graph-bfs flash-graph/conf/run_test.txt wiki-Vote-v3 wiki-Vote-index-v3 14`