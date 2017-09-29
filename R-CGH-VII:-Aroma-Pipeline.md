
In this part we will use some samples from Metastatic Prostate Cancer: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE14996

This dataset consist of 74 samples, and it will take 10-15 hours to run this analysis with all those samples, so you will work with 4 of those samples.

We will use the R package `aroma.affymetrix`, http://www.aroma-project.org/.

This package also need a set of annotation files, and it also requires the files to be arranged in a specific way. I have prepared a zip-file of the directory containing the raw data and the annotation files for the analysis, you can download the file [here](https://gubox.box.com/s/xkf1jdddr99y61y2g62fvihnmif1buln)

## Setup

- Download the zip file and extract it. Take a look at the how the files are structured.
- start R and change working directory to the folder you downloaded and extracted. If you run `dir()` you should see

```r
dir('aromaLab')
```

- load the package `aroma.affymetrix`
<!-- - By default `aroma` runs in a single-core processing, but you can enable it to run in parallel by the following line:-->

***

### Next: [Aroma pipeline](https://github.com/bcfgothenburg/HT17/wiki/R-CGH-VII:-Aroma-Pipeline)
### Previous: [DNAcopy](https://github.com/bcfgothenburg/HT17/wiki/R-CGH-IV:-DNAcopy)

