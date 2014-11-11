# Load a graph to FlashGraphR

Before running any graph algorithms on a graph, users need to first load the graph to FlashGraphR. There are multiple ways of loading a graph to FlashGraphR.

* Load a graph from a file that contains an edge list in the text format in Linux filesystem:
`g <- fg.load.graph("edge_list_file")`. While loading 
* Load a graph from a file that contains a graph in the FlashGraph format:
`g <- fg.load.graph("adj_list_file", index="index_file")`
* Load a graph from iGraph.
`g <- fg.load.igraph(ig)`
* Load a graph in the FlashGraph format to SAFS.


The current graph algorithms provided by FlashGraphR:

FIXME

Some examples of using FlashGraphR

To compute eigen values and vectors, we can run

<pre>
multiply  &lt;- function(x, extra) {
    fg.multiply(fg, x)
}
res  &lt;- arpack(multiply, sym=TRUE, options=list(n=fg.vcount(fg), nev=3, ncv=8))
</pre>