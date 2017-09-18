# GWAS Results

Now we will use the two result files and the frequency file (gwas-data.clean.frq) to investigate the results and visualize them.

## Merge results with marker information.

For this part you need the files diseasetrait.assoc, quanttrait.qassoc and gwas-data.clean.frq files.

Not all information we want is in the result files from PLINK. Most notably, the minor allele frequency (MAF) and the number of individuals (N) that had a non-missing genotype for the different SNPs are missing. But this information is in the gwas-data.clean.frq file.

1. Read the gwas-data.clean.frq file to R using the read.table() function and store it in a data frame called _info_.
2. Look at the data frame using the head() function. 




***
### Next: [Plots](https://github.com/bcfgothenburg/HT17/wiki/R-GWAS-VI:-Plots) 
### Previous: [Data analysis](https://github.com/bcfgothenburg/HT17/wiki/R-GWAS-IV:-Data-analysis) 