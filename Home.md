FlashGraph is an SSD-based semi-external memory graph processing engine. FlashGraph stores vertex state in memory and the edge lists of vertices on SSDs. It is optimized for a high-speed SSD array or other high-speed flash storage. Its current implementation is tightly integrated with [SAFS](https://docs.google.com/document/d/1OpsuLZw60MGCZAg4xO-j-1_AEWm3Yc2nqKKu8kXotkA/edit) (Set Associative File System) to take advantage of the high I/O throughput of an SSD array. Due to the natural of semi-external memory graph engine, FlashGraph has very short load time and small memory consumption when processing very large graphs, which enables us to process a billion-node graph in a single machine. Thanks to the high-speed SSDs, it also has performance comparable to in-memory graph engines such as PowerGraph.

Performance compared with PowerGraph

![runtime](http://www.cs.jhu.edu/~zhengda/FlashGraph/perf1.png)

![memory consumption](http://www.cs.jhu.edu/~zhengda/FlashGraph/perf2.png)

![runtime on page graph](http://www.cs.jhu.edu/~zhengda/FlashGraph/perf3.png)