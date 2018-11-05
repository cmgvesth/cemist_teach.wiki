* Open R studio
* Create and save a new R script file
* In this file, use the following commands to read in a SAM file from an NCBI BLASTn database search
* Instead of `[PATH]`, write the actual path to where the file is. Remember that the path should be in quotations marks

```
nn <- read.table(file = '[PATH]', comment.char = '@')
names(nn) <- c("QNAME", "FLAG", "RNAME", "POS", "MAPQ", "CIGAR", "RNEXT", "PNEXT", "TLEN", "SEQ", "QUAL", 
               "int_aling_score", "evalue", "int_edit_dist", "percent_id", "bitscore"	)

nn$percent_id <- as.numeric( gsub("PI:f:", "", nn$percent_id) )

unique(nn$QNAME)
unique(nn$RNAME)
gg <- aggregate(formula = QNAME ~ RNAME, data = nn, FUN=length) # number of hits per query
gg <- aggregate(x = list(nn$percent_id), by = list(nn$RNAME) , FUN=mean ) # average pident per query

library(ggplot2)

ggplot(data = nn, aes(x = RNAME, y = percent_id)) + geom_boxplot()  + theme(axis.text.x = element_text(angle = 90, hjust = 1))
```