Before we get started we need to get a few concepts sorted out. You are not expected to type in all of the following code until you reach the **Exercise**. For now, just read through and look back for future reference. 

# Basic usefull concepts
## File path
A path is the location of a file or program on a computer. When a file is saved on the `Desktop` of your computer the path to that files is actually `/harddrive/username/Desktop/filename`. The path is completely unique to a specific file. That is how you can have many files on your computer called `ticket.pdf` but not in the same folder. If you open your computer and go to your file browser, you can click your way to a view of files on your `Desktop` or in your `Documents` folder. Effectively, by clicking around like this, you are changing what is called the `working directory` which is where the computer will be looking for files. When you click a file on in your `Documents` folder you are referring to the file by it's `relative` path, as you are already telling the computer to look at that file with that name inside the `Documents` folder. If you search your computer for a file called `tickets.pdf` you will get a number of suggestions, each with an `absolute` path to the file, telling you exactly where on the computer the file is. Keeping track of working directories and file path is not difficult once it becomes a habit. 

## Function
A function in R is a piece of code that performs a specific action on whatever argument it is given. Let us say we define a function (`sumFunction`), it takes to arguments (`number1`, `number2`), sums them up and returns back the sum. Every time we use this function it will perform the same action with whatever arguments we provide. 
```
sumFunction <- function(number1, number 2){
   sum <- number1 + number2
   return(sum)
}  
```
Functions can be made at if required but R comes with a very large set of build in functions which you will be using. When a function is `build in` you can refer to it, simply by name, such as the function `length()` which returns the length of a vector. If a function is not built in it must be defined in the code, such as below or in a separate file. If the function is defined in a separate file, you must `load` the function in. This is done using the `source()` function, which takes the argument of a file path to the file which holds the function.  

# R basics
Please have a look at the basic information on [data types and data structures](https://github.com/cmgvesth/cemist_teach/wiki/R-data-types-and-structures) in R if you are not familiar with this already.
 
# Exercises

## BLAST comparisons
One of the most common operations in comparative genomics is the alignment. When making an alignment of two sequences (amino acids, nucleotides, sentences from a book) we measure how many changes would have to be made to make one sequence into another, which in turn gives us an idea of how similar the sequences are. There are many different ways of making alignments, that means, different software as well as different algorithms. Note that different software can use the same algorithm. The most widely used algorithm is the BLAST. BLAST has been implemented in many different software. 

A common way of using alignments is to compare a single gene/protein sequence to a set (a database) of sequences with known functions. When we run a BLAST comparison of a gene sequence on the NCBI BLAST webserver, we compare the sequence to the Non-redundant DNA database (nr). In the following you will work with the output of such an NCBI BLAST nr search, where the results have been downloaded as a `SAM` format.  

* Open R studio
* Create and save a new R script file for today's exercise
* All code should be written into this file and the file should be saved regularly! Use the `#` character to make text/notes. Note not to use special characters like the danish æ/ø/å. 
* Open and save the file from here: [Online BLAST output in SAM format](https://raw.githubusercontent.com/cmgvesth/cemist_teach/master/comparative_genomics/sam_Y0B918VA015-Alignment.sam) 
* Use the following commands to read in a SAM file from an NCBI BLASTn database search
* NOTE: Instead of `[PATH]`, write the actual path to where the file is. Remember that the path should be in quotations marks, a character string. 
```
nn <- read.table(file = '[PATH]', comment.char = '@')
```
 
The function used to read in this file is `read.table`. It takes an argument `file` which is the name and path for a specific file on the computer. It also takes an argument called `comment.char` short for 'comment character' which is a symbol or pattern in the file used to denote lines that are comments and not data. Open the SAM file as text in R to see that `@` is used as a comment character in SAM files.

* Use the `Environment` tab to click and inspect the `nn` object
* use the function `class()` to inspect the `nn` object 
* What type of data structure is `nn`? 
* What are the column names of `nn`?

Run the following command
```
names(nn) <- c("QNAME", "FLAG", "RNAME", "POS", "MAPQ", "CIGAR", "RNEXT", 
    "PNEXT", "TLEN", "SEQ", "QUAL", 
    "int_aling_score", "evalue", "int_edit_dist", "percent_id", "bitscore"	)
```
* What does the function `names(nn)` do? 
* Look at the values in the `percent_id` column, what is the format of the data, is it a number or text or both?
* Could you calculate a mean vlaue for the percent identety scores as the values look?  

```
nn$percent_id <- gsub("PI:f:", "", nn$percent_id)
nn$percent_id <- as.numeric( nn$percent_id)
```
* What is the effect of each of these commands? How could this be usefull? 
* The `unique()` function gives a list of, yes you got it, unique values in a vector
```
unique(nn$QNAME)
unique(nn$RNAME)
```

## Summarize data with `aggregate()`
When you aggregate data, you replace groups of observations with summary statistics based on those observations. The aggregate process involves two stages. 
* First, collate individual cases of raw data together with a grouping variable. 
* Second, perform which calculation you want on each group of cases. 

These two stages are wrapped into a single function. To perform aggregation, we need to specify three things in the code
* The data that we want to aggregate
* The variable to group by within the data
* The calculation to apply to the groups (what you want to find out).
You can look at the official R documentation for `aggregate()` [here](https://www.rdocumentation.org/packages/stats/versions/3.5.1/topics/aggregate)

The `aggregate()` function below performs the specific function of counting the number of rows in the dataframe `nn` that have unique combinations of `QNAME` and `RNAME`.
```
# Number of hits/rows in dataframe (nn) per query sequence (QNAME)
* Using the aggregate formular argument
one_2_one <- aggregate(formula = QNAME ~ RNAME, data = nn, FUN = length)
one_2_many <- aggregate(breaks ~ wool + tension, data = warpbreaks, mean)
many_2_one <- aggregate(cbind(Ozone, Temp) ~ Month, data = airquality, mean)
many_2_many <- aggregate(cbind(ncases, ncontrols) ~ alcgp + tobgp, data = esoph, sum)

```
* What is the format of the output? 
* What does the `formula = ` argument do? 
```
gg <- aggregate(x = list(nn$percent_id), by = list(nn$RNAME) , FUN=mean ) # average pident per query
```

```
library(ggplot2)

ggplot(data = nn, aes(x = RNAME, y = percent_id)) + geom_boxplot()  + theme(axis.text.x = element_text(angle = 90, hjust = 1))
```