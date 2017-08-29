  * [Getting Started](https://github.com/bcfgothenburg/HT17/wiki/Getting-Started) 
  * [Working with scripts](https://github.com/bcfgothenburg/HT17/wiki/Working-with-scripts) 
  * [Data Frames](https://github.com/bcfgothenburg/HT17/wiki/Data-Frames) 
  * [Reading and writing text files](https://github.com/bcfgothenburg/HT17/wiki/Reading-and-writing-text-files) 
  * [Plotting](https://github.com/bcfgothenburg/HT17/wiki/Plotting) 
  * [Install Packages](https://github.com/bcfgothenburg/HT17/wiki/Install-Packages) 

## Getting started
*	Open RStudio (or RGui)
*	Try typing a simple mathematical expression (e.g. _1+2_ ) in the console and press enter. The code is run immediately. 
    *	You can see the code you ran in the console, but it cannot be edited. You can however go through the latest commands run by pushing the _up_ key on your keyboard, edit them, and run them again. If you run a lot of code this will be messy, and the code is also deleted when you quit RStudio.


## Working with scripts
*	Open a new file and save it in a suitable location. It is a good idea to save it using an `.R` ending, so you know that it is R code in the file. Also, using spaces in file names may cause trouble, so try to use `_` instead. Do as much work as possible in this file, so that you can go back and see what you did.
    *    You can use `#` to write comments in your code, so that it is easier to read or to remember why you did what you did. Anything written on a line after `#` will be disregarded when running the code.
*	Type the same expression as before into your new file. You can run a line by putting your marker on the line (by clicking it), and then either click the “Run” button in the top left corner of the editor, or press Ctrl+R.
    *	Save the expression into a variable called `my_expr` using the `->` command and run the code again
*	On a new line use the `print()` function to print the value of your new variable (place the variable name inside the parentheses and the function will understand that this is what you want to print).
    *	When working from the editor simply typing the variable name on a row will print it, but if you run the entire script from another location you need the `print()`  function.
    *	What happens if you put citation marks around the name of the variable in the `print()` function?
*	Run the entire script. You can do this by 
    *	marking all code (using the pointer or Ctrl+A) and press Ctrl+R, or
    *	marking all code and press the “Run” button, or
    *	pressing the “Source” button in the top right of the editor, which runs the entire script
    *	Using the `source()` function, using the file including its directory as argument, e.g:

        ```source("C:/My_R_Scripts/My_script.R")```

        This is the case where the `print()` function will be needed (without it nothing will be printed in the console).


## Data frames
*	Some data sets suited for training and testing are always loaded when starting RStudio. One of these is _Orange_. Use the `head()`, `tail()`, `summary()`, and `dim()` functions to take a look at the data set. Typing `?Orange` will give you the help page for the data set. You can also print the entire data frame by simply typing `Orange`.
*	Now, let’s say that we are only interested in tree number 3. 
    *	First take a look at the column called _Tree_ using the dollar sign `$`.
    *	Using the `==` command you can find out which of the elements in this column that are equal to 3. Type

        ```Orange$Tree==3```
    *	What you got is a vector of _logical_ values. You can use the `which()` function to get which places in the vector that contains `TRUE`. 
    *	Using square brackets `[]` you can now extract the part of the data frame that contains tree number 3. Remember that inside the square brackets you first tell which rows, then which columns you want to see, and an empty space means that all should be used. 
    *	Save this in a data frame called `Orange_out` in your script.


## Reading and writing text files
*	The next thing to do is to print the `Orange_out` data to a tab separated text file using the `write.table()` function. It is possible to look at tab separated files in Excel, but always start with a simple text editor as Excel may hide certain elements, and also make changes (for example the gene SEP15 may be interpreted as a date and turned into 01/09/2015 when imported into Excel). 
    *	Play around with the different arguments in `write.table()` and see what happens.
    *	Now use the `read.table()` function to read the same data into R again, and save it as `Orange_in`. 
    *	Are `Orange_in` and `Orange_out` identical? Use the `summary()` function on each of them. Is there any difference? 

## Plotting
*	Now let’s use the `plot()` function to take a closer look at the original _Orange_ data. 
    *	Start with plotting _circumference_ on the x-axis vs _age_ on the y-axis.
    *	The plot function has a parameter called `col` that sets the colors of the points. It needs one single color, or a vector as long as the plotted vectors. Colors can be defined both by text strings and by numbers. Make all points blue by adding `col="blue"` to the function call. Remember that different arguments need to be separated by commas.
    *	Plot the different trees in different colors by adding the _Tree_ column from the _Orange_ data frame as a `col` argument (instead of "blue").
*	Use the `hist()` function to make histograms of the _circumference_ and _age_ (one at a time) from the data frame.


## Bioconductor
*	In the following lectures different packages from Bioconductor will be used. Usually packages are installed with the function `install.packages()`, but not packages from Bioconductor. The easiest way to install a Bioconductor package is to google "_install bioconductor_" and follow the instructions. Try installing the package `limma`.
*	To use the `limma` package you need to load it with the `library()` function. Both 

    ```library(limma)``` 

    and 

    ```library("limma")```

    will do the job.
*	We will not use the `limma` package until next week, but you can use the `help()` function or `?` to read an introduction about the package. 

