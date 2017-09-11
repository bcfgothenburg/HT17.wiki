This part is for you to learn some more if you still have some time left when you are done with the rest. We will analyze a different set of data from another platform, which contains more groups and therefore more comparisons.


1. Go to http://www.ebi.ac.uk/arrayexpress/experiments/E-GEOD-33005/ and read the description. Download the _Raw data_ and the _Sample and data relationship_ (sdrf) file.

2. The names of all the raw data files can be found in a column called _Array Data File_ in the sdrf-file. Rename this column to _FileName_ (in a text editor or excel) and try to read the file with `readTargets()`.
3. Look at the targets data frame. There are a lot of missing values. Look where the _NA_ values start and compare with your text file at that location. Can you see something strange there?
4. Remember that everything written after a `#` will be disregarded? It's the same in data files. The column causing the problems is not needed in the analysis, so you can remove it (or only the symbols that are causing the problem) and try to load the targets file again. 
5. This is Agilent data, so we can use the `read.maimages()` function. Use it to read the data.
6. Do background correction with `backgroundCorrect()` using the _normexp_ method.
7. Do quantile normalization using the `normalizeBetweenArrays()` function.
8. If you have saved your data in a variable called _y_ the following code calculates the 95th percentile of the negative probes, and only keep regular probes that are at least 10% higher than this 95th percentile on at least 4 arrays, and saves the remaining data in a variable called _y0_:

    ```
    neg95 <- apply(y$E[y$genes$ControlType==-1,],2,function(x) quantile(x,p=0.95))
    cutoff <- matrix(1.1*neg95,nrow(y),ncol(y),byrow=TRUE)
    isexpr <- rowSums(y$E > cutoff) >= 4
    y0 <- y[y$genes$ControlType==0 & isexpr,] 
    ```

    The last row tells R to keep probes with control type 0 (that is, the regular probes) and that are expressed above background (with a _TRUE_ value in the _isexprs_ vector).

9. In this study we have four different groups: the saline group and the three levels of corn oil. The following code creates a design matrix with saline as reference (intercept). Saline is put as a reference simply by putting it first when inputting the levels. Run one line at a time and try to figure out what happens in each step before doing the next one:

    ```
    Treatment <- targets$Characteristics.treatment.
    levels<-c("10 ml/kg saline","2 ml/kg corn oil","5 ml/kg corn oil","10 ml/kg corn oil")
    Treatment <- factor(Treatment,levels=levels)

    design <- model.matrix(~Treatment)
    colnames(design) <- c("Intercept","corn2","corn5","corn10")
    ```

10. Use `lmFit()` to fit the linear models.
11. Since the experimental design is simple (we are only interested in comparing the reference to the other, one at a time) we don´t need to state a contrast matrix. So continue with the `eBayes()` function directly.
12. Run the `decideTests()` function on your fit to see how many comparisons were upregulated and downregulated (don’t mind the intercept). You will get a very long list (one row for each probe), but the `summary()` applied to this list will give the information you are looking for.
13. Here we only look at the probe level. If we instead want to look at gene level we can use the `avereps()` function to calculate the average of probes representing the same gene. The `avereps()` function needs your data _y0_ together with the _ID_ argument which should be a list of gene names. Look at the head of the _genes_ data frame belonging to _y0_. In the column _SystematicName_ you can find the gene names. Use this column as input to the _ID_ argument in `avereps()`. Run the last three steps again with this new data. Did the results change?
14. Now create the top tables, one for each comparison, containing the complete results. The _coef_ argument in `topTables()` tells which coefficient in the design matrix to look at. Remember that the intercept is included in the design matrix, so _coef=1_ would give results for the intercept. 
15. Look at the head of your different top tables. Do you see a trend in the top fold changes and p-values?
16. Last task (this is quite difficult): 

    a. Try making your own volcano plot using `plot()`, with _minus log p-values_ on the y-axis and _log2 Fold Change_ on the x-axis. You can log the p-values with the `log()` function (or `log2()` or `log10()` if you want a different base). Use p-values and logFC from the top table for _10 ml/kg corn oil_. 

    b. Do the same plot again, but with genes with _adjusted p-values < 0.05_ in a different color. You can either use the `points()` function to plot more things in the same plot or use the _col_ argument together with a vector that defines the two groups of genes.

    c. Now do the same plot again, but this time you should change the color of genes with a log FC > 1 or < -1. If your top table is called _tt_ then `abs(tt$logFC)>1` will give you a vector with _TRUE_ values when the absolute value is above 1 and _FALSE_ otherwise.

    d. Do the same plot once more, but only color genes which are _both_ significant and with a large enough absolute value of the fold change. The `&` sign can be used to combine logical statements and returns a TRUE only if both are TRUE (this works in the same way when combining vectors):

        
    ```
    > TRUE&TRUE
    [1] TRUE
    > TRUE&FALSE
    [1] FALSE
    > FALSE&TRUE
    [1] FALSE
    ```

    e. You can use the _pch_ and _cex_ parameters to get a better looking plot. Try inputting different numbers (1,2,3 …) and see what happens. 
    f. To make the plot look really good use the _xlab_ and _ylab_ parameters to add some nice labels to your axes, and the _main_ argument to add a suiting title.




***
### Previous: [Results](https://github.com/bcfgothenburg/HT17/wiki/R-Expr-VI:-Results)  
