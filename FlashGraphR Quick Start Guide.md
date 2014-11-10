``FlashGraphR is an R binding of FlashGraph. It enables R users to process massive graphs with existing graph algorithm implementations in FlashGraph. Below show the steps of installing FlashGraphR.

## Step 0: Library dependency
`sudo apt-get install r-base-core`

Install Rcpp in R. In R environment, run `install.packages("Rcpp")`.

## Step 1: Compile FlashGraph
The steps of compiling FlashGraph is shown in [FlashGraph Quick Start](https://github.com/icoming/FlashGraph/wiki/FlashGraph-Quick-Start-Guide).

## Step 2: Compile FlashGraphR (the R bindings of FlashGraph)
To compile FlashGraphR, we run the following two commands in the top directory of FlashGraph.

`./install_FlashGraphR.sh`

## Step 3: run FlashGraphR
Before running FlashGraphR, we need to take Step 3-6 in [FlashGraph Quick Start](https://github.com/icoming/FlashGraph/wiki/FlashGraph-Quick-Start-Guide) to configure FlashGraph, generate graph data and load graph data to FlashGraph.

To use FlashGraphR, we need to follow the steps below:

Step A: load FlashGraphR in R

`>library("FlashGraphR")`.


Step B: set the configuration of FlashGraphR.

`>fg.set.conf("flash-graph/conf/run_test.txt")`.

At this point, we can start to use FlashGraphR. To see how many graphs that have been loaded to FlashGraph, run `fg.list.graphs()`.

Step C: create FlashGraphR object

`> fg <- fg.get.graph("facebook")`

Step D: run any graph algorithms on the graph.

`> res <- fg.clusters(fg, "weak")`

To compute eigen values and vectors, we can run

<pre>
multiply  &lt;- function(x, extra) {
    fg.multiply(fg, x)
}
res  &lt;- arpack(multiply, sym=TRUE, options=list(n=fg.vcount(fg), nev=3, ncv=8))
</pre>

All FlashGraph functions in R are named with the prefix of "fg.".
