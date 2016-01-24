## Spectral analysis
Load FlashR
```R
> library(FlashR)
```

Configure FlashR with a configuration file in the current directory.
```R
> fg.set.conf("./run_test.txt")
```

FlashR loads a graph in the text edge list format and constructs a FlashGraph graph automatically. FlashR is able to construct from a zipped file. The constructed graph is an undirected graph with 4,036,538 vertices and 34,681,189 edges.
```R
> fg <- fg.load.graph("./com-lj.ungraph.txt.gz", directed=FALSE)
> fg
FlashGraph ./com-lj.ungraph.txt.gz (U): 4036538 34681189
```

We compute connected components of this graph. The result shows that all vertices with edges are connected with each other, but there are 38,576 isolated vertices.
```R
> cc <- fg.clusters(fg, mode="weak")
> table(cc)
cc
     -1       0 
  38576 3997962 
```

We extract the largest connected component from the graph and construct a new graph with the largest connected component. The new graph has 3,997,962 vertices and 34,681,189 edges.
```R
> lccV <- which(cc == 0)
> lcc <- fg.fetch.subgraph(fg, vertices=lccV - 1, compress=TRUE)
> lcc
FlashGraph ./com-lj.ungraph.txt.gz-sub (U): 3997962 34681189
```

We compute eigenvalues of the largest connected component.
```R
> m <- fm.get.matrix(lcc)
> multiply <- function(x, extra) as.vector(t(m) %*% (m %*% fm.as.vector(x)))
> res <- arpack(multiply, sym=TRUE, options=list(n=nrow(m), nev=10, ncv=20))
```
