* Open R studio
* Create and save a new R script file
* In this file, use the following commands to read in a SAM file from an NCBI BLASTn database search
* Instead of `[PATH]`, write the actual path to where the file is. Remember that the path should be in quotations marks
 
The function used to read in thjis file is `read.table`. It takes an argument `file` which is the name and path for a specific file in the computer. It also takes an argument called `comment.char` short for 'comment character' which is a symbol or pattern in the file used to denote lines that are comments and not data. Open the SAM file as text in R to see that `@` is used as a comment character in SAM files.
```
nn <- read.table(file = '[PATH]', comment.char = '@')
```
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

nn$percent_id <- as.numeric( gsub("PI:f:", "", nn$percent_id) )

unique(nn$QNAME)
unique(nn$RNAME)
gg <- aggregate(formula = QNAME ~ RNAME, data = nn, FUN=length) # number of hits per query
gg <- aggregate(x = list(nn$percent_id), by = list(nn$RNAME) , FUN=mean ) # average pident per query

library(ggplot2)

ggplot(data = nn, aes(x = RNAME, y = percent_id)) + geom_boxplot()  + theme(axis.text.x = element_text(angle = 90, hjust = 1))
```