Before we get started we need to get a few concepts sorted out. 

### File path
A path is the location of a file or program on a computer. When a file is saved on the `Desktop` of your computer the path to that files is actually `/harddrive/username/Desktop/filename`. The path is completely unique to a specific file. That is how you can have many files on your computer called `ticket.pdf` but not in the same folder. If you open your computer and go to your file browser, you can click your way to a view of files on your `Desktop` or in your `Documents` folder. Effectively, by clicking around like this, you are changing what is called the `working directory` which is where the computer will be looking for files. When you click a file on in your `Documents` folder you are referring to the file by it's `relative` path, as you are already telling the computer to look at that file with that name inside the `Documents` folder. If you search your computer for a file called `tickets.pdf` you will get a number of suggestions, each with an `absolute` path to the file, telling you exactly where on the computer the file is. Keeping tract of working directories and file path is not difficult once it becomes a habit. 

### Function
A function in R is a piece of code that performs a specific action on whatever argument it is given. Let us say we define a function (`sumFunction`), it takes to arguments (`number1`, `number2`), sums them up and returns back the sum. Every time we use this function it will perform the same action with whatever arguments we provide. 
```
sumFunction <- function(number1, number 2){
   sum <- number1 + number2
   return(sum)
}  
```
Functions can be made at if required but R comes with a very large set of build in functions which you will be using. When a function is `build in` you can refer to it, simply by name, such as the function `length()` which returns the length of a vector. If a function is not built in it must be defined in the code, such as below or in a separate file. If the function is defined in a separate file, you must `load` the function in. This is done using the `source()` function, which takes the argument of a file path to the file which holds the function.  

### Data type

Data is a widely used word and can cover almost any sort of information. Your name can be a piece of data. The number of letters in your name can also be data. The type of data is something we deal with routinely in our everyday lives. We evaluate numbers according to another set of rules than letters. We put them together differently, letters form words whereas numbers become other numbers when put together. We interpret them differently, words have cultural and language meaning while numbers are unambiguous. And we can do different things with them, we can multiply numbers but not words.

All programming languages deal with data types. These are of huge importance as they determine which operations you can perform on the data. You can not divide two words and get a number, `monkey/dog = ?` but you can calculate the ratio of length of two words length(monkey)/length(dog) = 6/3 = 2. There are several basic R data types that are of frequent occurrence in routine R calculations. Though seemingly innocent, they can still deliver surprises.

* Integer values (from the Latin integer meaning “whole”) are numbers that can be written without a fractional component. For example, 21, 4, 0, and −2048 are integers, while 9.75 and -5.5 are not.
* Decimal numbers, refers to any number written in decimal notation, although it is more commonly used to refer to numbers that have a fractional part separated from the integer part with a decimal separator (e.g. 11.25). Decimal values are called numerics in R.
* Logical variables can only take on two values, TRUE or FALSE. A logical value is often created via a comparison between variables.
* Character objects are used to represent string values in R. A string can be created using single quotes or double quotes, ‘this is a string’ and “this is a string”.
* Factors are variables which take on a limited number of different values; categorical variables. Categorical variables enter into statistical models differently than continuous variables, storing data as factors insure that the modeling functions will treat such data correctly.

Pay attention to types of data when doing an analysis. R will try to guess the data types when importing data from a file and if the guess is not as you expected, it might interfere with the functions used in later stages.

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