``FlashGraphR is an R binding of FlashGraph. It enables R users to process massive graphs with existing graph algorithm implementations in FlashGraph. Below show the steps of installing FlashGraphR.

## Step 0: Library dependency
`sudo apt-get install r-base-core`

Install Rcpp in R. In R environment, run `install.packages("Rcpp")`.

## Step 1: Compile FlashGraph
The steps of compiling FlashGraph is shown in [FlashGraph Quick Start](https://github.com/icoming/FlashGraph/wiki/FlashGraph-Quick-Start-Guide).

## Step 2: Compile FlashGraphR (the R bindings of FlashGraph)
To compile FlashGraphR, we run the following command in the top directory of FlashGraph.

`./install_FlashGraphR.sh`

**NOTE** The following libraries have to be installed in order to install FlashGraphR.

`sudo apt-get install libeigen3-dev, libstxxl-dev, zlib1g-dev`

## Step 3: run FlashGraphR
Before running FlashGraphR, we need to take Step 3-6 in [FlashGraph Quick Start](https://github.com/icoming/FlashGraph/wiki/FlashGraph-Quick-Start-Guide) to configure FlashGraph, generate graph data and load graph data to FlashGraph.

To use FlashGraphR, we need to follow the steps below:

Step A: load FlashGraphR in R

`>library("FlashGraphR")`.

FlashGraphR runs in a standalone mode if SAFS isn't configured. Users can load graphs in graph data in the FlashGraph format or in text edge list format directly from Linux filesystem.

Step B: load a graph from Linux filesystem.

`> fg <- fg.load.graph("wiki-Vote.txt")`

Step C: run any graph algorithms on the graph.

`> res <- fg.clusters(fg, "weak")`

All FlashGraph functions in R are named with the prefix of "fg.".
