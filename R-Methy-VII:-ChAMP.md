In this part we will use another dataset:

```r
library(ChAMP)
testDir=system.file("extdata",package="ChAMPdata")
```

## Champ Analysis

See the manual
http://www.bioconductor.org/packages/release/bioc/vignettes/ChAMP/inst/doc/ChAMP.html for ChAMP.

Perform a full pipeline analysis of the data with `ChAMP`. The latest version of ChAMP is able
to use several cores. If your server or computer has more cores, you may specify more
threads at the same time to make function faster, but which may cost more memory. To
detect how many cores your computer has, type `detectCores()`.
