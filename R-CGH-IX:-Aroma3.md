Next you will use the results from the previous step and perform CBS segmentation.

- To setup the model use the function `CbsModel()`, the parameter is the result from your previous analysis with `doCRMAv2()`, store your results in a valiable names `sm`.
- To run the segmentation use the function `fit(sm, verbose=-10 )`, this takes 10-15 minutes.

## Visualization

Next step is to perform illustrate the Copy Number Profiles for the tumors.

- First you will link the ChromosomeExplorer to the segmentation model,  this is done using the function 
`ce <- ChromosomeExplorer(sm)`
- Then to fit the model for all chromosomes, run:

```{r, eval=FALSE}
process(ce, verbose=verbose)
```