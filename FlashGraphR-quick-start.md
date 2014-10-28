FlashGraphR is an R binding of FlashGraph. It enables R users to process massive graphs with existing graph algorithm implementations in FlashGraph. Below show the steps of installing FlashGraphR.

## Step 0: Library dependency
`sudo apt-get install r-base-core`

Install Rcpp in R. In R environment, run `install.packages("Rcpp")`.

## Step 1: Compile FlashGraph
The steps of compiling FlashGraph is shown in [FlashGraph Quick Start](https://github.com/icoming/FlashGraph/wiki/FlashGraph-Quick-Start-Guide).

## Step 2: Compile FlashGraphR
`R CMD build flash-graph/Rpkg`

`R CMD INSTALL FlashGraph_0.1-0.tar.gz`