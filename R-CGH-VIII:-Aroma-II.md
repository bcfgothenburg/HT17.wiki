#  Estimate Raw Copy Number

The first step in the analysis is to calculate raw copy numbers from the data.
For this you will use the [CRMA v2](http://www.aroma-project.org/vignettes/CRMAv2/) method.
This method consist of several steps, including QC, calibration, normalization, and calulation of raw copy numbers.

These steps can also be run with one single function `doCRMAv2()`.

- run the `doCRMAv2()` function with the data.
    + the first of the arguments is the name of the folder containing your data (the folder inside the folder `rawData`)
    + the second is the name of the annotation, use the name of the `cdf` file without the cdf extension.
    + store your results in a valiable named `ds`
- This will take 20-25 minutes. While you wait, get some coffee or tea or read through the Vignette CRMAv2 on the aroma website.

4. Which files were created during the CRMAv2 analysis?


***

### Next: [Aroma segmentation](https://github.com/bcfgothenburg/HT17/wiki/R-CGH-IX:-Aroma-III)
### Previous: [Aroma pipeline](https://github.com/bcfgothenburg/HT17/wiki/R-CGH-VII:-Aroma-Pipeline)


