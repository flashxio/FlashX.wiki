``FlashGraphR is an R binding of FlashGraph. It enables R users to process massive graphs with existing graph algorithm implementations in FlashGraph. Below show the steps of installing FlashGraphR.

## Step 0: Library dependency
`sudo apt-get install r-base-core`

Install Rcpp in R. In R environment, run `install.packages("Rcpp")`.

## Step 1: Compile FlashGraph
The steps of compiling FlashGraph is shown in [FlashGraph Quick Start](https://github.com/icoming/FlashGraph/wiki/FlashGraph-Quick-Start-Guide).

## Step 2: Compile FlashGraphR (the R bindings of FlashGraph)
To compile FlashGraphR, we run the following two commands in the top directory of FlashGraph.

`R CMD build flash-graph/Rpkg`

`R CMD INSTALL FlashGraph_0.1-0.tar.gz`

When installing FlashGraphR, we might need to specify three environment variables to indicate the location of  FlashGraph and Rcpp. `RCPP_INCLUDE` is the path of the header file of Rcpp. `FG_DIR` is the path of the source code of FlashGraph. `FG_LIB` is the path of the directory where FlashGraph was build. All of the paths have to be the **absolute paths**. Therefore, the second command should run as follow:

`RCPP_INCLUDE=/path/to/rcpp/header/files FG_DIR=/path/to/FlashGraph/source/file FG_LIB=/path/to/FlashGraph/build R CMD INSTALL FlashGraph_0.1-0.tar.gz`

## Step 3: run FlashGraphR
Before running FlashGraphR, we need to take Step 3-6 in [FlashGraph Quick Start](https://github.com/icoming/FlashGraph/wiki/FlashGraph-Quick-Start-Guide) to configure FlashGraph, generate graph data and load graph data to FlashGraph.

To use FlashGraphR, we need to follow the steps below:

Step A: load FlashGraphR in R

`>library("FlashGraph")`.


Step B: set the configuration of FlashGraphR.

`>fg.set.conf("flash-graph/conf/run_test.txt")`.

At this point, we can start to use FlashGraphR. To see how many graphs that have been loaded to FlashGraph, run `fg.list.graphs()`.

Step C: create FlashGraphR object

`> fg <- fg.get.graph("facebook")`

Step D: run any graph algorithms on the graph.

`> res <- fg.clusters(fg, "weak")`

To compute eigen values and vectors, we can run

<pre>
    multiply <- function(x, extra) {
        fg.multiply(fg, x)
    }
    res <- arpack(multiply, sym=TRUE, options=list(n=fg.vcount(fg), nev=3, ncv=8))
</pre>

All FlashGraph functions in R are named with the prefix of "fg.".
