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

### Data structures
<!--more-->

R has five main types of objects to store data: vector, factor, multi-dimensional array, data frame, and list. These objects behave in different ways when exposed to different types of data (e.g. character, numeric, logical).
<ol>
	<li><strong>Vectors</strong> must have their values all of the same mode. If we combine mixed types of data in vectors, they will all be made into strings.</li>
	<li><strong>Arrays</strong>, a matrix, which is a 2-dimensional array, have the same behavior found in vectors.</li>
	<li><strong>Data frames</strong>, by default, a column that contains a character string in it is converted to factors.</li>
	<li><strong>Lists</strong>, each element on the list will maintain its corresponding mode.</li>
</ol>
Check the data class/type using the `class()` function. To see the class and examples of data in the data structure using the `str()` function.
<h3>Assigning values to variables</h3>
In R, you can use  both <code>=</code> and <code><-</code> as assignment operators. So what’s the difference between them and which one should you use?

The main difference between the two assignment operators is the scope. It’s easiest to see the difference with an example:

[code lang="r"]
> rm(x)
> mean(x=1:10) #[1] 5.5
> x #Error: object 'x' not found
[/code]

Here <code>x</code> is declared within the function’s scope of the function, so it doesn’t exist in the user workspace. Now, let’s run the same piece of code with using the <- operator:

[code lang="r"]
> mean(x <- 1:10)# [1] 5.5
> x # [1] 1 2 3 4 5 6 7 8 9 10
[/code]
<h3>Vectors and atomic vectors</h3>
The basic data structure in R is the vector. Members of a vector are officially called components. There are four common types of atomic vectors: logical, integer, numeric (double), and character. Atomic vectors are usually created with <code>c()</code> function, short for <em>combine</em>:

[code lang="r"]
vector_of_numerics <- c(1, 2.5, 4.5)
# Inspecting the structure
str(vector_of_numerics)
 num [1:3] 1 2.5 4.5
class(vector_of_numerics)
[1] "numeric"
[/code]

With the <code>L</code> suffix, you get an integer rather than a double

[code lang="r"]
vector_of_integers <- c(1L, 6L, 10L)
[/code]

Use <code>TRUE</code> and <code>FALSE</code> (or <code>T</code> and <code>F</code>) to create logical vectors

[code lang="r"]
vector_of_logicals <- c(TRUE, FALSE, T, F)
[/code]

Use <code>"</code> to create a vector of strings

[code lang="r"]
vector_of_characters <- c("these are", "some strings")
[/code]

We retrieve values in a vector by declaring an index inside a single square bracket `[]` operator. For example, the following shows how to retrieve a vector member. Since the vector index is 1-based, we use the index position 3 for retrieving the third member. Unlike other programming languages, the square bracket operator returns more than just individual members. In fact, the result of the square bracket operator is another vector, and s[3] is a vector 'slice' containing a single member `cc`.

[code lang="r"]
s <- c("aa", "bb", "cc", "dd", "ee")
s[3]
[1] "cc"
[/code]

If the index is negative, it would strip the member whose position has the same absolute value as the negative index. For example, the following creates a vector slice with the third member removed. If an index is out-of-range, a missing value will be reported via the symbol `NA`.

[code lang="r"]
s[-3]
[1] "aa" "bb" "dd" "ee"

s[10]
[1] NA
[/code]
<h3>Lists</h3>
Lists are different from atomic vectors because their elements can be of any type, including lists. You construct lists by using <code>list()</code> instead of <code>c()</code>:

[code lang="r"]
x <- list(1:3, "a", c(TRUE, FALSE, TRUE), c(2.3, 5.9))
str(x)
> List of 4
$ : int [1:3] 1 2 3
$ : chr "a"
$ : logi [1:3] TRUE FALSE TRUE
$ : num [1:2] 2.3 5.9
[/code]

Lists are sometimes called recursive vectors because a list can contain other lists. This makes them fundamentally different from atomic vectors. Lists are used to build up many of the more complicated data structures in R. For example, both data frames (described in data frames) and linear models objects (as produced by the <code>lm()</code> function) are lists.
<h3>Multi-dimensional array and matrices</h3>
Arrays are similar to matrices but can have more than two dimensions. A matrix is simply an array with 2 dimensions. All columns in a matrix must have the same mode (numeric, character, etc.) and the same length. To generate a 5 x 4 numeric matrix use the <code>matrix()</code> function. The function takes a vector of values, a value for a number of rows and columns and a number of optional arguments, such as <code>dimnames</code> which sets the row and column names.

[code lang="r"]
y <- matrix(1:20, nrow=5,ncol=4)

cells <- c(1,26,24,68)
rnames <- c("R1", "R2")
cnames <- c("C1", "C2")
mymatrix <- matrix(cells, nrow=2, ncol=2, dimnames=list(rnames, cnames))
   C1 C2
R1  1 24
R2 26 68
[/code]

The values <code>c(1,26,24,68)</code> are by default loaded into the matrix by columns first which are controlled by the <code>byrow</code> argument. When <code>byrow=TRUE</code> the values are loaded in by rows:

[code lang="r"] matrix(cells, nrow=2, ncol=2, dimnames=list(rnames, cnames), byrow=FALSE)
   C1 C2
R1  1 24
R2 26 68
matrix(cells, nrow=2, ncol=2, dimnames=list(rnames, cnames), byrow=TRUE)
   C1 C2
R1  1 26
R2 24 68
[/code]
<h3>Data frames</h3>
A data frame is more general than a matrix, in that different columns can be of different data types (numeric, character, factor).

[code lang="r"]
d <- c(1,2,3,4)
e <- c("red", "white", "red", NA)
f <- c(TRUE,TRUE,TRUE,FALSE)
mydata <- data.frame(d,e,f) [/code]

We reference a data frame column with the double square bracket `[[]]` operator. For example, to retrieve the ninth column vector of the built-in dataset `mtcars`, we write `mtcars[[9]]`. We can retrieve the same column vector by its name or with the `$` operator. Yet another way to retrieve the same column vector is to use the single square bracket "[]" operator. We prepend the column name with a comma character, which signals a wildcard match for the row position.

[code lang="r"]mydata[[2]]
[1] red   white red   NA
Levels: red white

mydata[["e"]]
[1] red   white red   NA
Levels: red white

mydata$e
[1] red   white red   NA
Levels: red white

mydata[,"e"]
[1] red   white red   NA
Levels: red white
[/code]
<div>
<h3>Data frame versus Matrix</h3>
A single row of a data frame is a one-row data frame, i.e. a list, not a vector. R won’t automatically treat data frame rows as vectors because a data frame's columns can be of different types. So converting them to a vector (which must be all of a single type) would be tricky to generalize. But if in your case you know all your columns are numeric (no characters, factors, etc), you can convert it to a numeric matrix yourself, using the <code>as.matrix()</code> function, and <strong>then</strong> treat its rows as vectors.

Create a simple data frame and an empty matrix of the same size
<pre>> my.df <- data.frame(x=1:2, y=3:4)
> my.df
  x y
1 1 3
2 2 4
> dim(my.df)
[1] 2 2
> my.matrix <- matrix(0, nrow=2, ncol=2)
> my.matrix
     [,1] [,2]
[1,]    0    0
[2,]    0    0
> dim(my.matrix)
[1] 2 2</pre>
Try assigning a row of my.df into a row of <code>my.matrix</code>
<pre>> my.matrix[1,] <- my.df[1,]
> my.matrix
[[1]]
[1] 1

[[2]]
[1] 0

[[3]]
[1] 3

[[4]]
[1] 0

> dim(my.matrix)
NULL</pre>
<code>my.matrix</code> became a list! Convert my.df to a matrix first before assigning its rows into <code>my.matrix</code>.
<pre>> my.matrix <- matrix(0, nrow=2, ncol=2)
> my.matrix[1,] <- as.matrix(my.df)[1,]
> my.matrix
     [,1] [,2]
[1,]    1    3
[2,]    0    0
> dim(my.matrix)
[1] 2 2</pre>
Now it works. Try using a row of <code>my.df</code> as input argument into a function that requires a vector, for example, stem-and-leaf-plot:
<pre>stem(my.df[1,])
Error in stem(my.df[1, ]) : 'x' must be numeric</pre>
Fails because <code>my.df[1,]</code> is a list, not a vector. Convert to a matrix before taking the row:
<pre>stem(as.matrix(my.df)[1,])

  The decimal point is at the |

  1 | 0
  1 |
  2 |
  2 |
  3 | 0
</pre>
</div>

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