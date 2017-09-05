We will continue with the iris data set and check if there might be an association between the _Sepal length_ and the _Petal length_.

6.	Plot the _petal length_ against the _sepal length_ to see if there might be a linear relationship between them.
7.	Do histograms of the _Sepal Length_ and the _Petal Length_  to check that they seem to follow a normal distribution

You will probably notice that the histograms shows something that doesn’t look completely normal. The reason is that the two length variables depends a lot on the species. In the plot below you can see the different species in different colors. Since the species influence the length so much we need to consider it when analyzing the lengths.

![Iris Scatterplot](https://github.com/bcfgothenburg/HT17/blob/master/Rplot01.png)

8.	Use the `lm()` function to do a linear regression. Use _Sepal Length_ as response variable and _Petal Length_ as predictor. Save the regression in a variable and look at the results using the `summary()` function.

9.	Now, do the same regression again, but include _Speices_ as covariate (predictor). Compare the effects (i.e. the slopes) for _Petal Length_ in both models. In the second model the effect is smaller. That is because a lot of the _Sepal Length_ is described by the _Species_. 


***
### Next: [T-test](https://github.com/bcfgothenburg/HT17/wiki/R-Statistics-I:-T-test)  
### Previous: [Logistic Regression](https://github.com/bcfgothenburg/HT17/wiki/R-Statistics-III:-Logistic-Regression)  