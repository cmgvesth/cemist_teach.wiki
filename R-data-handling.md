Before we get started we need to get a few concepts sorted out. You are not expected to type in all of the following code until you reach the **Exercise**. For now, just read through and look back for future reference. 

# Basic useful concepts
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

## Loading and viewing 
RStudio is a graphical interphase to the R programming language. It has several graphical implementations of R coding commands such as changing the working directory and installing packages. One of the primary operations in data analysis is the interaction with files and their contents. When a file is `loaded` into R, it has to be stored in some sort of R data structure. That will usually change the data one way or another, such as specifically stating that the values of a column are numbers and not a character. It is kind of like formatting a column in Excel. The process of `loading` in R is the only way that the R language can work with the data. In contrast, RStudio allows you to `view` the content of a file without `loading` it. This can be done by using the `Files` panel and clicking a specific file. This will open the file content in a tab and view it as in any other text editor. `Viewing` the file like this does not make the file accessible to the R programming language. It is, however, a useful way of inspecting a file **before** `loading`to make sure that the file is what you expect.    

# R basics
Please have a look at the basic information on [data types and data structures](https://github.com/cmgvesth/cemist_teach/wiki/R-data-types-and-structures) in R if you are not familiar with this already.
 
# Exercises

## BLAST comparisons
One of the most common operations in comparative genomics is the alignment. When making an alignment of two sequences (amino acids, nucleotides, sentences from a book) we measure how many changes would have to be made to make one sequence into another, which in turn gives us an idea of how similar the sequences are. There are many different ways of making alignments, that means, different software as well as different algorithms. Note that different software can use the same algorithm. The most widely used algorithm is the BLAST. BLAST has been implemented in much different software. 

A common way of using alignments is to compare a single gene/protein sequence to a set (a database) of sequences with known functions. When we run a BLAST comparison of a gene sequence on the NCBI BLAST web server, we compare the sequence to the Non-redundant DNA database (nr). In the following, you will work with the output of such an NCBI BLAST nr search, where the results have been downloaded as a `SAM` format.  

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

The `aggregate()` function below performs the specific function of counting the number of rows in the dataframe `nn` that have unique combinations of `QNAME` and `RNAME`. It uses the `formular=` argument to specify the grouping of the data. 
```
one_2_one_count <- aggregate(formula = QNAME ~ RNAME, data = nn, FUN = length)
one_2_one_mean <- aggregate(formula = percent_id ~ QNAME, data = nn, FUN = mean)
one_2_many_count <- aggregate(formula = QNAME ~ RNAME + POS, data = nn, FUN = length)
```
* What is the format of the output? 
* What does the `formula = ` argument do?
* Why are there multiple rows for some but not all `RNAME` values in the `one_2_many_count` dataframe? Open the `nn` dataframe from the Rstudio `Environment` tab and searchf for one of the `RNAME` in the searchbox in the upper right corner.   
* The following example uses the `by = ` argument. What does this code calculate? What does this way of using `aggregate()` do to the column names? 
```
gg <- aggregate(x = list(nn$percent_id), by = list(nn$RNAME) , FUN = mean )
```

## Protein FASTA files
FASTA files are the most common format of biological sequence data. In the core of it, FASTA formatted files are plain text files and can be opened in any text editor. Do not use software like Word to open such files, as that changes the basic file format. The FASTA format is a type of file structure which associates a piece of data with some information about the data. It is often used in bioinformatics because it allows for metadata to be directly linked to a sequence. The syntax of the FASTA format looks as follows: 
```
>jgi|Aspfu1|1|Afu1g00100_mRNA
ATGAGCGTTCGTCAAGTTCCAAAGCAAAGACGCACTTTGATCGAGTTTTCAGCGTTCAAGGAGGTCCCGT
GTATGCTGTTCTGCGTAGCGATGTTCTTTGGTTATATTGGATTCTTCAACCCCATTTTCTACATCGAAGC
GTTTGCTATCCAAAAGCATGCAATGGGAGAGACGCTTGCATTCCACCTTATCTCGATCCTAAATGCCACC
CATCGGTACGACAGGTGTTCTCCTCTTTTTCGCCAATCATCTAAAAAGAAGAACAAATTAG
>jgi|Aspfu1|2|Afu1g00110_mRNA
ATGCACTCCTGGATCGATATCCCCCTTCGTGATGGAAAAGACGCGGATGAGTGGGAATTAACTGAATCCA
AAGCCATCGCCAACATCGACCAGTGGTATCAAGAAGGACGACTGCTCTTCCCCCGCGATTCCCTCCAGGA
GTGGACATTGCCCGTCCACTGGCTCTCATCTGGTGTACTGTTAAAGACAAAGATCCGGAACACGCCCTGT
AG
```  
The consensus format is a header specified by the `>` symbol, followed by some sort of data. The content of the header is however not standardized and can contain as much or little information as can be imagined. The only rule is that the header must be unique within the file.

* Open and save the FASTA file from here: [protein FASTA file](https://raw.githubusercontent.com/cmgvesth/cemist_teach/master/comparative_genomics/Aspfo1_GeneCatalog_transcripts_20120615.nt.fasta.txt) 
* Again, use the `read.table()` function to read in the file. Here you can use the `header = ` argument to indicate if the file has a header or not (values for this argument are TRUE or FALSE) and the `sep = ` argument to tell the function which column separator is used in the file.

```
fasta_file <- read.table( file = [PATH], header=TRUE, sep='\t')
```
* Look at the resulting data structure. Does it associate the sequence data with the header? 

The `read.table` function is not designed to read FASTA files. Although there are external functions that can be installed to deal with FASTA files in R (see the Bioconductor project) we will here use a small function written specifically for this purpose (`cmg_read_fasta.R`). First, we must tell R to look for a function in a specific file, this is done using the source function.

* Open and save the `R` file containing the [`cmg_read_fasta()` function](https://bitbucket.org/tcve/cmgbiotech/raw/151cc1fb9996a740c875b6f1d1ee70ba9f00d12e/functions/cmg_read_fasta.R) 
* In your own R code, add the line `source('cmg_read_fasta.R')` execute. Note the tick marks around the name of the file and be aware that `source()` looks in the current working directory for the file unless you specify the file path. You should see a function appearing in the `Environment` tab. 

* Which arguments does the `cmg_read_fasta()` function take? You can find the inputs for the function in your `Environment` tab and under `Functions` header.
* Run the function `cmg_read_fasta()` (store it in the `fasta_file` object) to read in the downloaded FASTA file and setting each argument. You can set the `orgname` to anything you like.  
* The function adds columns to the data which were not there before, what are these, where do those values come from and what are the column types?
* Make a box plot, what does this tell you? 
```
boxplot(x = myData$length)
``` 

