We will now use the same school data set as we saw in the lecture.

10.	Load the data into a variable using the following command:

    ```
    mydata <- read.csv("https://stats.idre.ucla.edu/stat/data/binary.csv")
    ```

11.	View the first rows of the data using the `head()` function.

12.	Do a logistic regression using the `glm()` function with _admit_ as response and the other variables as predictors. Remember that to make R understand that it is a logistic model you want you need to say that your response is a binomial variable with the _family_ argument. Look at the results with the `summary()` function.

14.	Compute the odds ratios and confidence intervals for all significant predictors. You can use the same code as in the lecture, but you let the effect and standard error variables become vectors of the estimates for all significant predictors:

    ```
    b <- sfit$coefficients[2:6,1]
    se <- sfit$coefficients[2:6,2]
    ```


***
### Previous: [Linear Regression](https://github.com/bcfgothenburg/HT17/wiki/R-Statistics-II:-Linear-Regression)  