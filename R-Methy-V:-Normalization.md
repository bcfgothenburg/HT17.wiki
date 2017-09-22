The Minfi package has several possible normalization functions, depending on which method you prefer.

- Perform a normalization, using one of the available methods. One of them is particularly useful for comparing tumor and normal samples. Determine which one, and use that one. Put your normalized data in a variable named minfi.norm.
- If you look at the output from the normalization you see that the function also performs a background correction, which BC method is used?

**Note:** 

Because of a bug in minfi, if you use `preprocessNoob` followed by `preprocessQuantile` you need to add the following:

```r
myMinfiBC@preprocessMethod <- c(rg.norm = sprintf("Noob, dyeCorr=%s", TRUE))
```
where `myMinfiBC` contains the background corrected data.

### Questions:

6. Minfi also has a function to check the gender of each sample, plotSex(). Apply this function to your QC object and compare the plot to your sample sheet. Hand in the plot and your conclusion of the comparison
7. Which normalization method did you use with minfi?

***
### Next: [Analysis](https://github.com/bcfgothenburg/HT17/wiki/R-Methy-VI:-Analysis)  
### Previous: [Quality Control](https://github.com/bcfgothenburg/HT17/wiki/R-Methy-IV:-Quality-Control)
