## Spectral analysis
Load FlashR
```R
> library(FlashR)
```

Configure FlashR
```R
> fg.set.conf("/home/zhengda/run_test.txt")
```

FlashR loads a graph in the text edge list format and constructs a FlashGraph graph automatically. FlashR is able to construct from a zipped file.
```R
> fg <- fg.load.graph("/mnt/nfs/graph-data/com-lj.ungraph.txt.gz", directed=FALSE)
> fg
```


```
cc <- fg.clusters(fg, mode="weak")
table(cc)
```
