# Load a graph to FlashGraphR

Before running any graph algorithms on a graph, users need to first load the graph to FlashGraphR. There are multiple ways of loading a graph to FlashGraphR.

* Load a graph from a file that contains an edge list in the text format in Linux filesystem:
`g <- fg.load.graph("edge_list_file")`. FlashGraphR reads the graph in the edge list file and converts it into the FlashGraph format. The graph is kept in memory. The function returns a FlashGraphR object.
* Load a graph from a file that contains a graph in the FlashGraph format:
`g <- fg.load.graph("adj_list_file", index="index_file")`. A graph in the FlashGraph format has two parts: the graph file and the index file. When users specify an index file, FlashGraphR assumes that the input graph file is in the FlashGraph format. FlashGraphR reads the graph and its index and keeps them in memory. The function returns a FlashGraphR object.
* Load a graph from iGraph.
`g <- fg.load.igraph(ig)`. FlashGraphR converts the iGraph object into the FlashGraph format and keeps it in memory. The function returns a FlashGraphR object.
* Load a graph in the FlashGraph format to SAFS. Users need to use a SAFS tool [SAFS-util](https://github.com/icoming/FlashGraph/wiki/SAFS-user-manual#utility-tool-in-safs) to load a graph in the FlashGraph format to SAFS. Later, FlashGraphR can perform graph algorithms on the graph without loading it to memory. Right now, this is the only way of realizing the full power of FlashGraph to perform graph analysis. After loading a graph to SAFS, users need to invoke `fg.get.graph` to get a FlashGraphR object to access a graph on SAFS.

# The graph algorithms

Once a graph is loaded to FlashGraphR, users can perform graph algorithms on the graph. The graph applications supported by FlashGraph are listed below:
* weakly connected components: `fg.clusters(g, mode="weak")`
* strongly connected components: `fg.clusters(g, mode="strong")`
* graph transitivity: `fg.transitivity(g)`
* PageRank: `fg.page.rank(g)`
* triangle counting: `fg.directed.triangles(g)` and `fg.undirected.triangles(g)`
* scan statistics: `fg.topK.scan(g)` and `fg.local.scan(g)`
* coreness: `fg.coreness(g)`
* diameter estimation: `fg.diameter(g)`
* sparse matrix vector multiplication: `fg.multiply(g, input.vec)` and `fg.multiply(g, input.vec, transpose=TRUE)`
* eigensolver: `fg.eigen(g)`
* SVD: `fg.SVD(g)`
* spectral clustering: `fg.spectral.clusters(g, num.clusters, which="adj")`. It supports performing spectral clustering on adjacency matrix, Laplacian matrix and normalized Laplacian matrix.

## Examples of using FlashGraphR

To compute eigen values and vectors, we can run

<pre>
multiply  &lt;- function(x, extra) {
    fg.multiply(fg, x)
}
res  &lt;- arpack(multiply, sym=TRUE, options=list(n=fg.vcount(fg), nev=3, ncv=8))
</pre>

Another example of using FlashGraphR is to perform spectral clustering on the normalized Laplacian matrix of a graph.

<pre>
    d <- fg.degree(fg)
    d_.5 <- 1/sqrt(d)
    # multiply function for eigen on the normalized laplacian matrix.
    multiply <- function(x, extra)
    {
        print("multiply on the normalized Laplacian matrix")
        # D^(-1/2) * L * D^(-1/2) * x
        x - d_.5 * fg.multiply(fg, d_.5 * x)
    }

    eigen <- arpack(multiply, sym=TRUE,
                    options=list(n=fg.vcount(fg), which=which.eigen,
                                 nev=num.eigen, ncv=2 * num.eigen))

    vectors <- eigen$vectors
    vectors[abs(vectors) < 1e-15] <- 0
    kmeans(vectors, num.clusters)
</pre>

# Other functions

* `fg.list.graphs`: list all graphs loaded to FlashGraphR.
* `fg.exist.graph`: test if a graph has been loaded to FlashGraphR.
* `fg.vcount`: get the number of vertices in a graph.
* `fg.ecount`: get the number of edges in a graph.
* `fg.in.mem`: whether a graph is stored in memory or on disks.
* `fg.is.directed`: whether a graph is directed.
* `fg.degree`: get the degrees of all vertices.
* `fg.fetch.subgraph`: extract an induced subgraph.