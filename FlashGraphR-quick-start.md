FlashGraphR is an R binding of FlashGraph. It enables R users to process massive graphs with existing graph algorithm implementations in FlashGraph. Below show the steps of installing FlashGraphR.

## Step 0: Library dependency
`sudo apt-get install r-base-core`

Install Rcpp in R. In R environment, run `install.packages("Rcpp")`.

## Step 1: Compile FlashGraph
The steps of compiling FlashGraph is shown in [FlashGraph Quick Start](https://github.com/icoming/FlashGraph/wiki/FlashGraph-Quick-Start-Guide).

## Step 2: Compile FlashGraphR
We need to change three variables in `flash-graph/Rpkg/src/Makevars` to indicate the location of  FlashGraph and Rcpp: `RCPP_INCLUDE`, `FG_DIR` and `FG_LIB`. `RCPP_INCLUDE` is the path of the header file of Rcpp. `FG_DIR` is the path of the source code of FlashGraph. `FG_LIB` is the path of the directory where FlashGraph was build. All of the paths have to be the **absolute paths**.

`R CMD build flash-graph/Rpkg`

`R CMD INSTALL FlashGraph_0.1-0.tar.gz`

## Step 3: run FlashGraphR
In the R environment, we load FlashGraphR by invoking `library("FlashGraph")`. We set the configuration of FlashGraph in R by `fg.set.conf("flash-graph/conf/run_test.txt")`. Here we reuse the configuration file of FlashGraph used in [FlashGraph Quick Start](https://github.com/icoming/FlashGraph/wiki/FlashGraph-Quick-Start-Guide#step-5-set-configuration-files). All FlashGraph functions in R are named with the prefix of "fg."

fg.clusters              fg.get.graph             fg.set.log.level
fg.coreness              fg.get.params            fg.spectral.clusters
fg.degree                fg.is.directed           fg.SVD
fg.diameter              fg.list.graphs           fg.topK.scan
fg.directed.triangles    fg.local.scan            fg.transitivity
fg.ecount                fg.multiply              fg.undirected.triangles
fg.eigen                 fg.overlap               fg.vcount
fg.exist.graph           fg.page.rank             
fg.fetch.subgraph        fg.set.conf              
