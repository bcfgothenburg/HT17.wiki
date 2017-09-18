# GWAS Results

Now we will use the two result files and the frequency file (gwas-data.clean.frq) to investigate the results and visualize them.

## Merge results with marker information.

For this part you need the files diseasetrait.assoc, quanttrait.qassoc and gwas-data.clean.frq files.

Not all information we want is in the result files from PLINK. Most notably, the minor allele frequency (MAF) and the number of individuals (N) that had a non-missing genotype for the different SNPs are missing. But this information is in the gwas-data.clean.frq file.

1. Read the gwas-data.clean.frq file to R using the read.table() function and store it in a data frame called _info_.
2. Look at the data frame using the head() function.

The A1, A2 and MAF columns we can use as they are. The NCHROBS columns tells how many alleles that were non missing. If we divide that column by 2 we will get the number of individuals analyzed for each SNP. The SNP column we need to keep as an ID column so we can merge the SNP information with the correct result. The CHR column we have no use of so this one we will remove.

3. Create a new column N in your data frame that is NCHROBS/2. To add one extra column in the end of a data frame you can just set it in the way you usually do with a variable (write your own code instead of the dots)

info$N <- …

4. Remove the two columns CHR and NCHROBS from your data frame.

Your info data frame should now have five columns: SNP, A1, A2, MAF and N. 

### Disease Trait GWAS Results

5.	Read the PLINK results from the disease trait association analysis and store it in a data frame called _dis_.
6.	The results from PLINK contains a bit more information than we need for the final result table. Remove the columns you don’t need: A1 and A2 (since they are included in the info data frame) F_A, F_U and CHISQ.

We are now going to merge the results with the SNP information using the merge()function. This function takes a lot of arguments. If you look at the help file you will see them all. We are going to use 
*	x= Your result data frame
*	y= Your SNP information data frame
*	by.x= The ID column name (written within citation marks) in your result data frame, i.e the SNP column. 
*	by.y= The ID column name (written within citation marks) in your SNP information data frame, i.e the SNP column. 
*	all.x=T Since we want to use all the results even if they are not included in the information file. If there are top hits without information we will solve that later.
*	all.y=F Since we don’t need frequency and N for SNPs without result.

7.	Merge the results with the SNP information in to a new data frame called _dismerge_.
8.	Make sure you have all the columns you need for the final result table using head()

### Quantitative Trait GWAS Results
Now we will do the same for the quantitative trait GWAS

9.	Read in the quantitative results to a data frame called quant. 
10.	Remove the columns you don’t need for the final table (keep the SNP column since it’s the ID column)
11.	Merge the quant results with the SNP information to a quantmerge data frame
12.	Check that you have all you need for the final table.



***
### Next: [Plots](https://github.com/bcfgothenburg/HT17/wiki/R-GWAS-VI:-Plots) 
### Previous: [Data analysis](https://github.com/bcfgothenburg/HT17/wiki/R-GWAS-IV:-Data-analysis) 