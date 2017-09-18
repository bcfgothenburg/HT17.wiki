# Downloads
1. Go to http://pngu.mgh.harvard.edu/~purcell/plink/download.shtml and download PLINK. It is an executable file so you don’t need to install it.
2. Get a copy of the dataset _gwas-data.ped_, _gwas-data.map_ and _covs.txt_ from the USB stick provided.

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

The pop.phe stores an alternative dichotomous phenotype (a disease trait)
qt.phe stores an alternative continuous phenotype (a quantitative trait)



***
### Next: [Quality-control](https://github.com/bcfgothenburg/HT17/wiki/R-GWAS-III:-Quality-control) 
### Previous: [Instructions](https://github.com/bcfgothenburg/HT17/wiki/R-GWAS-I:-Instructions) 