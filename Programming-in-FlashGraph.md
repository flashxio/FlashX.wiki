# Vertex program

FlashGraph provides a flexible vertex-centric programming interface. FlashGraph adopts the actor programming
model, a concurrent programming model used by well-known languages such as Erlang and Scala. This model treats actors (vertices in our case) as the focal point of computation and control, and constructs a graph algorithm from the perspective of a vertex. In this programming model, each vertex performs user-defined tasks independently and interacts with other vertices as defined by program logic. A vertex affects the state of others by sending messages to them as well as activating them. Notably, FlashGraph allows a vertex to send messages to any vertex in the graph. We extend this model by allowing a vertex to read the vertex information of any vertex from SSDs as well as the state of any vertex in memory.


The FlashGraph API provides three run methods for
users to express graph algorithms (Figure 3). FlashGraph
executes the run method exactly once for each active vertex
in an iteration; the order of execution of this method on
vertices is subject to scheduling by FlashGraph. The execution of the run_on_vertex and run_on_message
methods is event-driven. FlashGraph pushes the execution of
run_on_vertex to SAFS, which executes the method on
a vertex if the vertex information requested by the vertex
from SSDs is ready in the page cache. FlashGraph executes
run_on_message on a vertex if the vertex receives messages from other vertices. The run_on_message method
may be executed even if a vertex is inactive in an iteration.

<pre>class vertex
{
  // run only on the vertex state.
  void run(graph_engine &graph);

  // run on the edge list of a vertex
  void run_on_vertex(graph_engine &graph, page_vertex &vertex);

  // process a message.
  void run_on_message(graph_engine &graph, vertex_message &msg);
};</pre>

Given the programming interface, breadth-first search can
be simply expressed as the code in Figure 4. If a vertex has
not been visited, it issues a request to read its neighbor list in
run and activates its neighbors in run_on_vertex. In this
example, vertices do not need to send messages to one another
so we do not need to implement run_on_message.

<pre>
class bfs_vertex
{
  void run(graph_engine &graph) {
    if (!has_visited) {
      vertex_id_t id = get_id();
      // Request vertex neighbor list from SAFS
      request_vertices(&id, 1);
      set_visited = true;
    }
  }

  void run_on_vertex(graph_engine &graph, page_vertex &vertex) {
    vertex_id_t dest_buf[];
    vertex.read_edges(dest_buf);
    graph.activate_vertices(dest_buf, num_dests);
  }

  void run_on_message(graph_engine &graph, vertex_message &msg) {
  }
};
</pre>