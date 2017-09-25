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


To do the full analysis will take several hours, so do the analysis step by step:

- load the data using `champ.load()`
- Perform QC with `champ.QC()`
- normalize the data using `champ.norm( , cores= )`, use several cores if your computer allows it.
- perform a SVD analysis `champ.SVD(beta=myNorm,pd=myLoad$pd)`
- if needed, perform a batch effect correction using `champ.runCombat()`
    - this one takes very long time som you might want to skip it for now and do it some other time.
- perform a single site analysis using `champ.MVP()`
- Perform a regional analysis `champ.DMR()`

### Questions

9.  *How many DMR's did you find?*
10. *How many of the DMR's are on chromosome 6?*


***
### Next: [ChAMP extra](https://github.com/bcfgothenburg/HT17/wiki/R-Methy-VIII:-ChAMP2)  
### Previous: [Analysis](https://github.com/bcfgothenburg/HT17/wiki/R-Methy-VI:-Analysis)
