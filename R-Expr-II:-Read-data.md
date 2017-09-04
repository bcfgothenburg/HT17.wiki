All installed packages are saved in the same place, each one in a separate folder. In the _estrogen_ package folder there is a folder called _extdata_ where the Affymetrix data that we will use is stored. This is where we will read our data, but not work with it. 

1. Use the function `system.file()` to locate this folder and save the path into a variable that you call _readdir_

   ```readdir <- system.file("extdata", package = "estrogen")```

2. Create a new folder on your computer where you will save this exercise. Use `setwd()` to set this folder to your current working directory. 

3. Open a new R-script file in R and save it in this directory.

You can use the `dir()` function to look at what is in the current working directory. Also, you can use another file path as argument in `dir()` to look at another directory. 

4. Use `dir()` to take a look at what files are in your current working directory and in the “extdata” folder. 

All files with a _.cel_ ending are data files, and the _targLimma.txt_ file is our targets file. You can go to this directory in windows Explorer (or a similar file manager on other operating systems) and open _targLimma.txt_ in a text editor to see how it looks.

5. Now use the `readTargets()` function to read the targets file, and save it as a variable called _targets_. The file is already in a nice format, so all you need to input is the path to the file (which you stored in the variable _readdir_) and the name of the targets file. Use the help file for `readTargets()` if you don't know how to write the arguments. 

6. Take a look your targets object to learn what information is included.

We will now read all the data into R. Since we work with Affymetrix data we use the `ReadAffy()` function from the _affy_ package.  You will need to input a vector of filenames (using the _filenames_ argument) and a path to the data files (using the _celfile.path_ argument). By default the samples get the same names as the data files, but since you have a sample name vector in the targets data frame you can use this together with the _sampleNames_ argument to give the samples proper names. Picking file names and sample names from the same data frame makes sure that they are in the same order.

7. Read in the data using the `ReadAffy()` function, and store it in an object called _rawData_.



***
### Next: [Quality control](https://github.com/bcfgothenburg/HT17/wiki/R-Expr-III:-Quality-control)  
### Previous: [Install and load packages](https://github.com/bcfgothenburg/HT17/wiki/R-Expr-I:-Install-and-load-packages)
