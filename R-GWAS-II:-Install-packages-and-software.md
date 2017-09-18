# Downloads
1. Go to https://www.cog-genomics.org/plink2 and download PLINK. It is an executable file so you don’t need to install it.
2. Get a copy of the dataset _gwas-data.ped_, _gwas-data.map_ and _covs.txt_ from the USB stick provided. Alternatively, get the bed/bim/fam files, they are smaller and contain the same information but in binary format. You can use PLINK to recode the binary files to the ped/map format later using the --recode command.

The example data includes SNP data from 168 individuals. There are about 730000 SNPs. 

The file gwas-data.map contains information about the SNP locations. Map-files always have the same structure:

1. Chromosome in the first column
2. SNP name in the second column
3. Genetic distance (in centimorgan) in the third column
4. Base pair position in the fourth column. 

In GWAS the genetic distance can be set to 0 for all SNPs. In this case it is actually provided.

The gwas-data.ped stores all the genotypes (this file is big so don’t try to open it). 

1. Family ID
2. Individual ID
3. Paternal ID
4. Maternal II
5. Sex (1=male, 2=Female)
6. Phenotype
7. Genotypes in the following columns (2 columns per SNP)

The covs.txt stores two alternative phenotypes. A disease (categorical) trait _c_ and a continuous (quantative) trait _q_ and some covariates (sex, age and bmi).

To make the rest of the lab a bit easier to work with you can copy the executable plink file into the folder where you store your data.

If you chose to copy the bed/bim/fam files from the USB you can get the ped/map files by running the command:

plink --bfile gwas-data --recode --out gwas-data

at the command line.



***
### Next: [Quality-control](https://github.com/bcfgothenburg/HT17/wiki/R-GWAS-III:-Quality-control) 
### Previous: [Instructions](https://github.com/bcfgothenburg/HT17/wiki/R-GWAS-I:-Instructions) 