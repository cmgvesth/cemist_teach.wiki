
* Download these four different FASTA files, read them into four different objects, like the illustrative example below.
 * [Aspamb1_GeneCatalog_proteins_20160910.aa.fasta](https://raw.githubusercontent.com/cmgvesth/cemist_teach/master/comparative_genomics/Aspamb1_GeneCatalog_proteins_20160910.aa.fasta)
 * [Aspalli1_GeneCatalog_proteins_20161018.aa.fasta](https://raw.githubusercontent.com/cmgvesth/cemist_teach/master/comparative_genomics/Aspalli1_GeneCatalog_proteins_20161018.aa.fasta)
 * [Aspall1_GeneCatalog_proteins_20160910.aa.fasta](https://raw.githubusercontent.com/cmgvesth/cemist_teach/master/comparative_genomics/Aspall1_GeneCatalog_proteins_20160910.aa.fasta)
 * [Aspalbe1_GeneCatalog_proteins_20160720.aa.fasta](https://raw.githubusercontent.com/cmgvesth/cemist_teach/master/comparative_genomics/Aspalbe1_GeneCatalog_proteins_20160720.aa.fasta)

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
 
