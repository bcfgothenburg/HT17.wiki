### Course: VT17 Bioinformatics in Genomics (SC00027)
<hr>

**The purpose of this exercise for you to become familiar with the workflow used to analyze targeted sequencing data.**

>Your task is to identify possible disease causing mutation for two patients with Alpers syndrome. <br>Write a report where you shortly describe the different steps taken to identify the mutations, include details you may consider important. At the end of the report, list your candidate genes and outline how you ended up with such list.

>>Answers to marked questions with a 'Q', are for you to explore different output files, you do not need to include them in the report


## The Data

Our data involves exome sequencing data from two affected individuals with Alpers syndrome (which is a progressive neurodegenerative disorder) and one control sample from a healthy individual.
You can find the article [here](http://onlinelibrary.wiley.com/doi/10.1002/mgg3.115/full).

## The server

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users):
```
    ssh -X your_account@rudy.biomedicine.gu.se
```

Set the environment by:

```
   cp /home/teacher3/.bashrc .
   source .bashrc
```

This file contains the paths to some tools you will be using.

***
### Next: [Exome II: QC and trimming](https://github.com/bcfgothenburg/HT17/wiki/Exome-II:-QC-and-trimming)
