The purpose of the following exercise is to illustrate the advantages and disadvantages of different databases, analysis tools and systems to gain information about protein or gene sequences. Most of the systems have many functionalities and here we will only scratch the surface. You are not required to write down your answers to the questions below but you are expected to work through each part in the class.

# Patric
Pathosystems Resource Integration Center ([PATRIC](https://www.patricbrc.org/)) is a source of genomes data as well as online tools for sequences analysis. 
![PATRIC](https://github.com/cmgvesth/cemist_teach/blob/master/pictures/Screen%20Shot%202018-11-07%20at%2013.57.19.png)
* Open PATRIC website and search for `Vibrio anguillarum` in the search box on the front page
* Select `Vibrio anguillarum 775` and notice that it has one contig, so one sequence of DNA representing the chromosome. 
* Notice that on this page there are statistics for both the PATRIC and RefSeq annotations. This is because PATRIC has its own annotation pipeline. 
* Click the download button and select to download genomic DNA (`*.fna`), protein (`*.faa`), gene sequences (`*.ffn`) and the gene locations (`*.gff`) for the PATRIC annotations. This gives you a file for each data type but a download of a single compressed file. 
* Go back to the front page and search for `Vibrio anguillarum` again. On the result page, click the `Genome` link to get a list of all the genomes. 
* Select three genomes and click the Download icon on the right. Under `more options` you get the same options to download as for the single genome. This will again create a zip archive. You do not have to do this, but it is an efficient way of downloading more genomes. 

# antiSMASH
antiSMASH, fungal and bacterial versions ([antismash 3.0](https://antismash.secondarymetabolites.org)). antiSMASH allows the rapid genome-wide identification, annotation, and analysis of secondary metabolite biosynthesis gene clusters in bacterial and fungal genomes. It integrates and cross-links with a large number of in silico secondary metabolite analysis tools that have been published earlier. antiSMASH is powered by several open source tools: NCBI BLAST+, HMMer 3, Muscle 3, Glimmer 3, FastTree, TreeGraph 2, Indigo-depict, PySVG and JQuery SVG.
![](https://github.com/cmgvesth/cemist_teach/blob/master/pictures/Screen%20Shot%202018-11-12%20at%2010.05.19.png)
* Open the antiSMASH server
* Under `Data Input`, select `Upload file` and then `BROWSE`
* Select the nucleotide sequence genome FASTA file (*.fna) from the PATRIC download exercise.
* A new box should appear offering to upload `Feature annotations (optional, GFF3 format)`. This is a file telling where on the DNA sequence the individual genes are found. This information is not normally found in FASTA files of gene sequences.
* Upload the `*.gff` file from the PATRIC download exercise.
* If you did not have such a file, antiSMASH can be run without and will go through a process of gene calling for the genomic nucleotide sequence. This takes longer but might sometimes be the easy option.
* Put your email in the email box and click submit. 
* Open a new tab with the antiSMASH front page and click the `Open example output` 
* You will see a table with a very colorful column o the left, listing a number of different clusters. On the top you have a small colorful ball with a number in it, corresponding to the same colors and cluster numbers on the left of the table.
* Click on one of the clusters. In the panel `Gene cluster description` you will see a line (representing the genomic DNA) and a number of boxes (representing each of the genes in the gene cluster). When you click the genes it will tell you information about the gene and links to several databases and resources.
* What are the clusters found under the `Homologous gene clusters` panel? 
* How similar is the best match of `Homologous gene clusters` to the query cluster? 
* You should receive an email with the antiSMASH result link very soon. Click the link to open.
* How many clusters were identified? 
* Click one of the clusters, how similar is the best match of `Homologous gene clusters` to the query cluster? 
* What is the information under the `Detailed annotation` panel?
* Can you download the cluster? In what format can you download it?  

# JGI
Joint Genome Institute ([JGI](https://jgi.doe.gov/)) is a source of genomes data as well as online tools for sequences analysis. 
![JGI](https://github.com/cmgvesth/cemist_teach/blob/master/pictures/Screen%20Shot%202018-11-07%20at%2013.57.33.png)

* Open the `IMG` from the JGI homepage, under `Data``
* Search for `Vibrio anguillarum` under the tab `Find Genomes` and `Genome search
* What is the function of the information in the column `Sequence status`?
* Beneath the table there is a long list of information you can add to the table, try a few of them, like `* Biosynthetic Cluster Gene Count` what does this information tell you? Remember to click the `Redisplay` button.
* Note that the `Export` button will export the table as seen but not the genome data
* Select all the genomes and add them to `the cart`. Note that in the top of the screen you will not have 6 genomes in your cart. You are automatically moved to the `Genome cart` page. 
* Select two genomes and click the `Add scaffolds to cart`. This will add the scaffolds of the selected genomes to the scaffolds cart. You are automatically moved to the `Scaffolds cart` page. 
* Select all the scaffolds and click the `Uload & Export & Save` tab and then the `Fasta Nucleaic acid file`. this will open the data in the browser window as FASTA format. On my computer I then have to copy and paste it into a text file :S You might be able to right click and `save as` a text file but on mine it saves the HTML of the webpage. Try and see what happens. 
* Check that the number of FASTA entries (lines starting with `>`) is the same as the number of scaffolds in your scaffold cart. Use the search function of your text editor. Note that all scaffolds are saved in the same file like this.
* This is not a very practical methods for downloading large sets of genomes at once.   

# NCBI
The National Center for Biotechnology Information ([NCBI](https://www.ncbi.nlm.nih.gov/)) is a source of genomes, gene and protein data as well as literature (PubMed) and many online tools for sequences analysis. 
![NCBI](https://github.com/cmgvesth/cemist_teach/blob/master/pictures/Screen%20Shot%202018-11-07%20at%2013.57.01.png)

* Go to the NCBI webpage and search for the gene name `melA`
* What database does the NCBI search engine look in as default (trick question :) )
* How many protein entries are found for this search? 
* How many gene entries are found for this search? 
* Refine the search by using field specification and `AND`/`OR` statements like the following
    * melA[All Fields] AND ("Bacillus"[Organism] OR "Bacillus"[Organism] OR Bacillus[All Fields])
* Select the protein entries, you should get a list of the matching protein records from the NCBI protein database 
* Mark a few of the entries (the tick boxes on the left)
* Download the FASTA entries by using the `Send to` button, selecting `File` and then FASTA
* At the top of the search results where should be a grey box with a text similar to `See the results of this search (5 items) in our new Identical Protein Groups database.` Click the results and the help page. What are `Identical Protein Groups`? 
* From these results, what is the proposed function of melA?
* There should be five groups of identical proteins for the search you have done. How many sequences are in the largest and the smallest group?
* If you click on the FASTA entry for one of the groups you get only one sequence, why is that? 
* Save the FASTA entry for the group with the most member in a file. 

# InterPro
InterPro - Protein sequence analysis & classification ([Interpro](https://www.ebi.ac.uk/interpro/)). InterPro is a resource that provides a functional analysis of protein sequences by classifying them into families and predicting the presence of domains and important sites. To classify proteins in this way, InterPro uses predictive models, known as signatures, provided by several different databases (referred to as member databases) that make up the InterPro consortium.
![](https://github.com/cmgvesth/cemist_teach/blob/master/pictures/Screen%20Shot%202018-11-12%20at%2010.05.26.png)
* Open the file you saved for the `melA` sequence on NCBI. Make sure it is an amino acid sequence and not nucleotides. Copy and paste the sequence into the search window, click `Submit`
* What are `Homologous superfamilies`?
* Based on these results, what are the proposed functions for `melA`? 
* What type of information/data is used to describe the function on this protein? 
* Click on of the `Homologous superfamilies` bars and click on the link to the page describing that family. 
* Note the written description and references for the domain. 
* Click the `Proteins matched` on the left, what does this information tell you? 
* Click the `Species` on the left, what does this information tell you?  
* Can you download the matched proteins and/or the species sequences? 

# UniProt
UniprotKB ([UniProt](https://www.uniprot.org))
* UniProtKB/TrEMBL (unreviewed) contains protein sequences associated with computationally generated annotation and large-scale functional characterization. 
* UniProtKB/Swiss-Prot (reviewed) is a high quality manually annotated and non-redundant protein sequence database, which brings together experimental results, computed features and scientific conclusions.
![Uniprot](https://github.com/cmgvesth/cemist_teach/blob/master/pictures/Screen%20Shot%202018-11-07%20at%2013.52.16.png)
On UniProt you can search for genes by name, organisms or identifiers. From a list of search matches, you can download or compare search results. 
* Can you think of a reason you would have to download publically available gene/protein or genome sequences? 
* Go to the UniProt webpage and search for `melA`
* How many search hits are found? 
* Under `Popular organisms` in the left, add `Bacillus`, how many hits are found now? 
* Are all these hits from species of Bacillus? 
* Open one of the hits in a new tab. From the information in this tab, what is the proposed function of melA? 
* What is the `Annotation score` and how can this be used? 
* Select five sequences from species of Bacillus (tickbox on the left of the result table)
* Click the `Download` tab at the top of the table and select FASTA, save this file for use further down
* Click the `Align` tab at the top of the table
* In the new window you will see so-called multiple alignments of the sequences. What does the `*` character indicate in this alignment representation? 
* How many `Similar positions` are found in the alignment? 
* What is the differences between `Similar positions` and `Identical positions`
* In the section called `Tree` there is a figure, what does this represent? 
* On the far left is a column with `Annotation` and `Amino acid properties`, what do these tickboxes do?
* Note the window here where you can paste in a sequence not found in the UniProt hit list. That could be a sequence of a gene/protein that you have from your own work. 
* Keep the window with the alignment result open for future reference. 
 
# MAFFT
MAFFT Multiple alignment program for amino acid or nucleotide sequences ([MAFFT version 7](https://mafft.cbrc.jp/alignment/server/)). The MAFFT server lets you work more on the alignments described above than you can on the UniProt server.
![](https://github.com/cmgvesth/cemist_teach/blob/master/pictures/Screen%20Shot%202018-11-12%20at%2010.05.32.png)
* Go to the MAFFT web service, [MAFFT version 7](https://mafft.cbrc.jp/alignment/server/)
* Load in the file downloaded from UniProt above
* Click the `submit` button at the very bottom
* The initial result should be similar to that from UniProt
* Click the `View` button and then the `open MSAViewer in a new window`. This will give a colorful and detailed view of the alignment from before. Note that this graphical overview can only be downloaded one "frame" at a time. 
* Back at the result page, click the `Phylogenetic tree` button, which takes you to a page where you can select how to make the tree. Trees are a good method for visualizing relative distances/relationships between sequences. 
    * Note here that Neighbor-Joining trees (NJ) require conserved sites across all sequences to make a tree. If one of the sequences is of very different length (by mistake usually) there will be no such sites and a tree cannot be made. MAke sure to inspect the alignment before making a tree. 
* Create the tree using the `GO` button and when it is done, click the `View tree in Phylo.io`
* Inspect the tree and compare it to the tree from UniProt, is there more information in this tree?
* On the tree result page, note the section on `Result (for external tree viewers)`. Here you can download the tree as a plain text format and view offline in R or my favorite graphical tool [Figtree](http://tree.bio.ed.ac.uk/software/figtree/).  


