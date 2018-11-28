# Protein sequence lengths

* Download and decompress this [Zip archive](https://github.com/cmgvesth/cemist_teach/blob/master/comparative_genomics/proteinFASTA.zip) containing four different protein FASTA files, read them into four different objects, like the illustrative example below. You should change the `orgA` names to something that reflects the name of the file. 
```
source('cmg_read_fasta.R')

orgA <- cmg_read_fasta(filename = 'fileA.fsa', type = 'aa', orgname = 'orgA')
orgB <- cmg_read_fasta(filename = 'fileB.fsa', type = 'aa', orgname = 'orgB')
orgC <- cmg_read_fasta(filename = 'fileC.fsa', type = 'aa', orgname = 'orgC')
orgD <- cmg_read_fasta(filename = 'fileD.fsa', type = 'aa', orgname = 'orgD')
```
* Combine them all into one dataframe by using the function `rbind()`, short for `row bind`, meaning that the dataframes are put together by rows. This requires that theya ll have the same names columns, which they do in this examples. 
```
allFSA <- rbind(orgA, orgB, orgC, orgD)
```
* Install the package `ggplot2` using the `Packages` tab or the function `install.packages('ggplot2')` in the Console. If you choose the `install.packages()` option, pay attention to that your computer may require you to use single or double quotes around the function name. Note the quotation marks when referring to the package name.
* Load the package using the `Packages` tab or the function `library('ggplot2')` in the `Console`

Note that the package is named `ggplot2` but the function is called simply `ggplot`. The `ggplot` ([ggplot2.org](https://ggplot2.tidyverse.org/)) library uses a concept of layers to build a plot one element at a time. The first step is to define the data to be plotted. The most important page for `ggplot` is the documentation pages ([docs.ggplot2.org/current/](https://ggplot2.tidyverse.org/reference/)) where you can find examples of almost all uses of the `ggplot` functions. We will use a set of gene counts to illustrate the functionalities of `ggplot`. More details on `ggplot` can be found in this very good introduction [Harvard plotting with `ggplot`](https://cmgbiotech.files.wordpress.com/2016/11/introduction-to-r-graphics-with-_code_ggplot2__code_.pdf). The `ggplot()` function is used to set the data for the plotting. It is then combined with other functions to create different plots. 
```
ggplot(data = allFSA, aes(x = orgname, y = length)) + geom_boxplot()
``` 
In `ggplot` land, aesthetic, or `aes` for short, means 'something you can see'. Examples include position (i.e., on the x and y-axes), color ('outside' color), fill ('inside' color), shape (of points), line type and size (points). 

* Run the `ggplot` example above and add the `fill` argument to the `geom_boxplot()` function call, not the `ggplot()` function. You can pick whatever color you like. You can refer to colors by name (red, blue, green) or by HEX key (if you know those by heart ;), such as '#4286f4' for a blue. Note that you have to state the color in quotes regardless. 
* Remove the fill argument again. In the `ggplot()` function, add a fill argument within the `aes()` and set this equal to `orgname`(no quotes, this is a reference to the name of the column in the data). What does this do?
* Try out the following commands, note how the `+` sign is used to add features to the plot.
```
p1 <- ggplot(data=allFSA, aes(x = length, fill = orgname)) + geom_histogram(position = "dodge")
p2 <- ggplot(data=allFSA, aes(x = length, fill = orgname)) + geom_histogram(position = "stack")
p3 <- ggplot(data=allFSA, aes(x = length, fill = orgname)) + geom_histogram() + facet_grid( .~ orgname)
p4 <- ggplot(data=allFSA, aes(x = length, fill = orgname)) + geom_histogram() + facet_grid(orgname ~.)
```
* Create a boxplot using a facet grid
* Other plot types include `geom_bar()`, `geom_density()`, `geom_violin()`, try them out with different `facet_grid()`. Pay attention to that some plots require both `x` and `y` parameters while others compute the `y` parameter for you, like the histogram. 
* Is there a significant difference between protein lengths between species? 
* Create the plot which you think makes the best representation of the protein length variation across the organisms. Save this plot to a pdf. Remember to give it a meaningful name. 
```
ggsave(plot = p1, filename = '[filename]', device = 'pdf')
```

# Heat maps
Heatmaps were widely used in the analysis of gene expression and were made in white to red colors resembling fire, hence the name. Heatmaps are basically a matrix of data where the color intensity of the individual cells corresponds to a value.
The most common function for making heatmaps are the built-in heatmap and `heatmap.2()` which is part of the `gplots` package. The `heatmap.2()` offers more control of the plot like `ggplot` does for other types of plot. Although it is possible to make heat maps in `ggplot` it is not straightforward and I would advise using `heatmap.2`. For now, we will use the `heatmap.2()` function.

```
install.packages('gplots')
library(gplots)

organisms <- c('orgA', 'orgB', 'orgC', 'orgD')
measure1 <- c(1,2,1,2)
measure2 <- c(4,3,5,6)
measure3 <- c(2,1,1,1)
measure4 <- c(6,5,6,5)
measureData <- data.frame(organisms, measure1, measure2, measure3, measure4)
```
We must extract the actual matrix values for the plot. These are the values that will give rise to the colors. The final format must be a matrix. Such a structure has two attributes named `rownames()` and `colnames()` referring to the row and column names of the matrix. These are not part of the data itself but stored as these separate attributes. We can set these attributes using the `rownames()` and `colnames()` functions.

```
matrixData <- measureData[,2:ncol(measureData)]
matrix <- data.matrix(matrixData)
rownames(matrix)
# NULL
colnames(matrix)
# [1] "measure1" "measure2" "measure3" "measure4"
 
rownames(matrix) <- measureData$organisms
```
Using build-in heatmap
```
heatmap(matrix)
heatmap(matrix, margins = c(10,10))
heatmap(matrix, margins = c(10,10), col=(cm.colors(5)), xlab='Measures',
ylab='Organisms', main = 'Example heatmap')
```
Using `heatmap.2()`
```
heatmap.2(matrix)
heatmap.2(matrix, margins = c(10,10))
 
heatmap.2(matrix, margins = c(10,10), col=(cm.colors(5)), xlab='Measures',
ylab='Organisms', main = 'Example heatmap')
 
heatmap.2(matrix, margins = c(10,10), col=c('red', 'blue', 'green', 'orange') ,
Colv = FALSE, dendrogram='row', xlab='Measures', ylab='Organisms',
main = 'Example heatmap', trace="none")
```
The `trace="none"` option removes a default, which is to add a line to each column, which I find distracting but can be useful in some cases. The distance of the line from the center of each color-cell is proportional to the size of the measurement.

## Protein count summary
* Use `aggregate()` to make a summary table for the protein lengths like shown below. What values are calculated?
```
pcount <- aggregate(allFSA$length, by = list(allFSA$orgname), FUN=summary)
```
* The `pcount` dataframe will look odd in the `View` pane. Try to write `pcount` into the `Console` and hit enter, it should show you a matrix of values.
* Use the `pcount` dataframe to create a heat map with one axis being the organisms and the other the protein length summary values from `pcount`. Adjust `rownames()`, `colnames()`, `margins` and other relevant parameters. 
* This is not a `ggplot()` and can not be saved using `ggsave()`. Other plots can be saved as follows:
```
pdf(file = '[FILENAME]') # open a pdf file
heatmap.2(matrix) # write into the pdf
dev.off() # close the pdf
```

### Send this plot to the teacher along with four lines of text describing the figure and how it could be used.

# Large-scale BLAST comparisons
In many comparative genomics studies we want to make large-scale sequence comparisons, that is, we want to know which of all the proteins/genes in one strain is found in a set of other strains or species. A common method for this is a large number of BLAST comparisons. The problem with this approach is that it is time-consuming. BLAST is sensitive, which makes it good but also slow. Other algorithms try to approach this problem and many of them are doing a good job of it. So far, most of these are only available as command-line tools, so the workshop on Linux will be of help to you. If you encounter things in your project where you need to do this type of large-scale comparative genomics please make sure to research the options. Here is a link to a useful article on the issue, [DIAMOND – A game changer?](https://www.polarmicrobes.org/diamond-a-game-changer/).

For now, you will work with some data that was created the old fashion BLAST way. The data reflects a comparison of four Aspergillus species against each other. The four genomes are available from the NCBI BLAST databases and the comparisons were set up by uploading local protein FASTA files (that were originally downloaded from GenBank) and selecting one other genome as the search database. This creates a total of 16 BLASt comparisons, 16 tabs on your browser if you run it in parallel. In the table below, the organisms are labeled as `orgA` and so forth, while each blast comparison is illustrated by a `b1` notation. Each `bx` represents a BLAST comparison of all the proteins in `orgA` to all the proteins in `orgB` and is a single data file downloaded from the BLAST result page (Table(csv) format). It is not useful to look at this type of analysis in the BLAST online viewer, as it creates a page for each comparison (each protein) which in this case is around 12.000 pages!     

```
---------------------------------|
     | orgA | orgB | orgC | orgD |
---------------------------------|
orgA |  b1  |  b2  |  b3  |  b4  | 
---------------------------------|
orgB |  b5  |  b6  |  b7  |  b8  | 
---------------------------------|
orgC |  b9  |  b10 |  b11 |  b12 | 
---------------------------------|
orgD |  b13 |  b14 |  b15 |  b16 | 
---------------------------------|
```
The 16 BLAST files have already been created (each took between 40 minutes - 1,5 hours to run on a browser) and you can download them as a compressed [ZIP archive](https://github.com/cmgvesth/cemist_teach/blob/master/comparative_genomics/blast.zip). 
* Download and unzip the file. That should make a folder with 16 BLAST output files and four protein FASTA files.  
* Move the folder to the directory you have been using as your working directory in R. 
* Set your working directory to be the unpacked folder with all the 16 + 4 files. 
* Look at the file names, do that have something in common we could use to select all those files? 
* Do not get scared at the next bunch of code :) This example is supposed to illustrate some of the difficulties you face working with data and what sort of things you can do to deal with it.
* Okay, so you should have a folder with the 16 BLAST output files and your R code with the correct working directory.

The goal here is to make a heat map matrix plot showing how many percent of the proteins in `orgA` have a match in `orgB`. To calculate this we need to count the number of proteins in the FASTA files. We also need to read in the BLAST tables.
* Open one of the BLAST files and look at it. Is there anywhere in the file or the file name where you can see which organism the protein match comes from? Unfortunately no, so that is annoying. We will fix this by comparing the protein identifiers in the BLAST output to that of the FASTA file and getting the organism name from there. 
* You will use a number of different functions and you are not expected to understand the details, but you are expected to see why you need to perform the action :)
* First we will go through each function and there will be an explanation, then the whole thing gets put together in a large `for` loop which you will copy, paste and run. Remember to run all code from the R file and not the `Console`.
* A `for` loop performs a specific action for each element stated inside the `()`. The actions performed are enclosed by `{}` curly brackets. 

Use `list.files` to get all the FASTA files from the working directory. There were four files in the ZIP archive, how many files are in `fastafiles`?
```
fastafiles <- list.files(pattern = 'faa')
```
Create data.frame with blank observation (NA), and two columns with names. This data frame will be used as a template for adding new rows from each FASTA file. 
```
fastaEntries <- data.frame(orgname = NA, sequenceid = NA) 
```
Now, the next part will be performed inside a `for` loop, but for the explanation, we will just look at this for one file. First, all the lines in the file are stored. FASTA files do not have columns so there are not files headers (`header = FALSE`). 
```
lines <- read.csv(file = file, header = FALSE) 
```
Next, we want to look at the protein identifiers, so we actually only need the FASTA headers and not the sequences. So we fish those out using the `grep()` function. The column name `V1` is what R calls the columns when no column names are given. The pattern is the FASTA header indicator `>`. To make life easier, we rename the column to `header` using the `names()` function. 
```
headers <- as.data.frame( lines[  grepl(pattern = '>', lines$V1) ,  ]) 
names(headers) <- "header"
```
Now comes a tricky part. Look at one of the FASTA headers. It is simply a line of text, with an identifier first, we need that, and then we need the organism name. Unfortunately, the organism name is somewhere in the line within square brackets, `[orgA]`. For some FASTA entries, there are no organism names at all. Fortunately, we just need one name for the entire file. First, we use the `gsub()` function to find the unknown string of characters between the two square brackets. That is done using a technique called regular expressions and the pattern that matches our line looks like this `'>.+\\s\\[(.+)\\]'`. Do not worry too much about this, but know that regular expressions can be very useful when working with text data. As stated, some of the headers do not have organisms names and do not fit the pattern, they just come out as standard FATSA headers, so we remove that by selecting names that contain `Aspergillus`. We store it all in a column we call `orgname`.      
```
headers$orgname <- gsub(pattern = '>.+\\s\\[(.+)\\]', replacement = '\\1', x = headers$header)   
headers$orgname <- unique( headers$orgname[ grepl(pattern = 'Aspergillus', x = headers$orgname)] )
```
We get the sequence identifiers in a similar manner and store them in another column, `sequenceid`. 
```
headers$sequenceid <- gsub(pattern = '>(\\S+)\\s.+', replacement = '\\1', x = headers$header) 
```
We then add the data from the FASTA headers of one file to the `fastaEntries` where we will end up having all the headers from all four files together. 
```
fastaEntries <- rbind(fastaEntries, headers[, c('sequenceid','orgname' )] )
```
Finally, we remove the empty record we created when we first made `fastaEntries`, use the `unique()` function to check that all our 4 organisms are in the data frame and count the number of proteins for each organism and store it in a new data frame `fastaEntries_count`. 
```
fastaEntries <- fastaEntries[!is.na(fastaEntries$orgname), ] # remove the blank observation
unique(fastaEntries$orgname)
fastaEntries_count <- aggregate(formula = sequenceid~orgname, data = fastaEntries, FUN = length )
```
Putting it all together it looks like this. Spend a bit of time checking all the data frames. 
```
fastafiles <- list.files(pattern = 'faa')
fastaEntries <- data.frame(orgname = NA, sequenceid = NA) 

for (file in fastafiles) {
  lines <- read.csv(file = file, header = FALSE) 

  headers <- as.data.frame( lines[  grepl(pattern = '>', lines$V1) ,  ]) 
  names(headers) <- "header"

  headers$orgname <- gsub(pattern = '>.+\\s\\[(.+)\\]', replacement = '\\1', x = headers$header)   
  headers$orgname <- unique( headers$orgname[ grepl(pattern = 'Aspergillus', x = headers$orgname)] )

  headers$sequenceid <- gsub(pattern = '>(\\S+)\\s.+', replacement = '\\1', x = headers$header) 

  fastaEntries <- rbind(fastaEntries, headers[, c('sequenceid','orgname' )] )
}


fastaEntries <- fastaEntries[!is.na(fastaEntries$orgname), ] # remove the blank observation
unique(fastaEntries$orgname)
fastaEntries_count <- aggregate(formula = sequenceid~orgname, data = fastaEntries, FUN = length )
```

Now, we will do something very similar in processing the BLAST files. Unfortunately, there are no headers (`header = FALSE`), so the data frame gets useless column names, so we have to set them using the `names()` function and BLAST documentation to know what the columns mean. We also have to fetch the organisms names from the above FASTA records using a `%in%` notation and limit the data to make it more manageable by only selecting columns we need. 
```
blastfiles <- list.files(pattern = 'csv')
blastEntries <- data.frame(qorg = NA, qacc = NA, sorg = NA, sacc = NA, percent_id = NA, alignment_length = NA)

for (file in blastfiles) {
  print(file)
  blastfile <- read.csv(file = file, header = FALSE) 
  names(blastfile) <- c("query_accver" , "subject_accver" , "percent_identity" , "alignment_length" , 
                        "mismatches" , "gap_opens" , "q_start" , "q_end" , "s_start" , "s_end" , 
                        "evalue" , "bit_score" , "percent_positives")
  # Get organsism names from AFSTA records
  blastfile$subjectOrg <- unique( fastaEntries[fastaEntries$sequenceid %in% blastfile$subject_accver,]$orgname )   
  blastfile$queryOrg <- unique( fastaEntries[fastaEntries$sequenceid %in% blastfile$query_accver,]$orgname )

  # Select columns 
  blasthits <- blastfile[, c('queryOrg','query_accver', 'subjectOrg','subject_accver', 'percent_identity', 'alignment_length' ) ]
  names(blasthits) <- c("qorg","qacc","sorg","sacc","percent_id","alignment_length")
  
  blastEntries <- rbind(blastEntries, blasthits)
}

blastEntries <- blastEntries[!is.na(blastEntries$qorg), ] # remove the blank observation
unique(blastEntries$qorg)
unique(blastEntries$sorg)
unique(paste(blastEntries$sorg, blastEntries$qorg))
```
Last but not least, we count how many hits are between organsism and make it a percentage by using the total number of proteins from the protein records. We use the `length()` and the `unique()` functions to count this. Why do we need both (hint, look at the BLAST file)? 

```
# Alternative aggregate() versions
tt_long <- aggregate(formula = sacc~qorg+sorg, data = blastEntries, FUN = length)
tt_long <- aggregate(formula = qacc~qorg+sorg, data = blastEntries, FUN = length)

# aggregate() usiing lenth() and unique()
tt_long <- aggregate(formula = qacc~qorg+sorg, data = blastEntries, FUN = function(x) length(unique(x)))
tt_long <- merge(x = tt_long, y = fastaEntries_count, by.x = 'qorg', by.y = 'orgname') 
tt_long$percent_qcc <- tt_long$qacc/tt_long$sequenceid*100

library(reshape)
tt_wide <- cast(tt_long, qorg ~ sorg, value = c('qacc') ) # counts
tt_wide <- cast(tt_long, qorg ~ sorg, value = c('percent_qcc') ) # percentages
tt_matrix <- as.matrix( tt_wide[, 2:length(names(tt_wide))] )
colnames(tt_matrix) <- names(tt_wide[, 2:length(names(tt_wide))])
rownames(tt_matrix) <- tt_wide$qorg

heatmap.2(tt_matrix, margins = c(10,10), trace = 'none', na.color = 'black')
heatmap.2(tt_matrix, margins = c(10,10), trace = 'none', na.color = 'black', col = c('orange', 'red', 'blue'))
heatmap.2(tt_matrix, margins = c(10,10), trace = 'none', na.color = 'black', breaks = c(80,90,95,100))
```

* What does the `na.color = 'black'` do? 
* The `col = c('orange', 'red', 'blue')` sets a color range, but what does it also do? 
* What does the `breaks = c(80,90,95,100)` do? What influence does it have on the colors? 
* Why are the numbers in this matrix not symmetrical? 

## Send the plot you think is the best to the teacher along with four lines of text describing the figure and how it could be used.

# Well done :) 
![Well done](https://github.com/cmgvesth/cemist_teach/blob/master/comparative_genomics/That-s-All-Folks-the-looney-tunes-show-38740983-1600-900.jpg)
