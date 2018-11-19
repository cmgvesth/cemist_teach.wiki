### Data type

Data is a widely used word and can cover almost any sort of information. Your name can be a piece of data. The number of letters in your name can also be data. The type of data is something we deal with routinely in our everyday lives. We evaluate numbers according to another set of rules than letters. We put them together differently, letters form words whereas numbers become other numbers when put together. We interpret them differently, words have cultural and language meaning while numbers are unambiguous. And we can do different things with them, we can multiply numbers but not words.

All programming languages deal with data types. These are of huge importance as they determine which operations you can perform on the data. You can not divide two words and get a number, `monkey/dog = ?` but you can calculate the ratio of length of two words `length(monkey)/length(dog) = 6/3 = 2`. There are several basic R data types that are of frequent occurrence in routine R calculations. Though seemingly innocent, they can still deliver surprises.

* Integer values (from the Latin integer meaning “whole”) are numbers that can be written without a fractional component. For example, 21, 4, 0, and −2048 are integers, while 9.75 and -5.5 are not.
* Decimal numbers, refers to any number written in decimal notation, although it is more commonly used to refer to numbers that have a fractional part separated from the integer part with a decimal separator (e.g. 11.25). Decimal values are called numerics in R.
* Logical variables can only take on two values, TRUE or FALSE. A logical value is often created via a comparison between variables.
* Character objects are used to represent string values in R. A string can be created using single quotes or double quotes, ‘this is a string’ and “this is a string”.
* Factors are variables which take on a limited number of different values; categorical variables. Categorical variables enter into statistical models differently than continuous variables, storing data as factors ensure that the modeling functions will treat such data correctly.

Pay attention to types of data when doing an analysis. R will try to guess the data types when importing data from a file and if the guess is not as you expected, it might interfere with the functions used in later stages.

### Data structures
R has five main types of objects to store data: vector, factor, multi-dimensional array, data frame, and list. These objects behave in different ways when exposed to different types of data (e.g. character, numeric, logical).

* Vectors must have their values all of the same mode. If we combine mixed types of data in vectors, they will all be made into strings
* Arrays, a matrix, which is a 2-dimensional array, have the same behavior found in vectors.
* Data frames, by default, a column that contains a character string in it is converted to factors.
* Lists, each element on the list will maintain its corresponding mode.

Check the data class/type using the `class()` function. To see the class and examples of data in the data structure using the `str()` function.

#### Assigning values to variables
In R, you can use both `=` and `<-` as assignment operators. So what’s the difference between them and which one should you use?
The main difference between the two assignment operators is the scope, which is where in the code the variable will be "visible" to the software. It’s easiest to see the difference with an example:
```
> rm(x)
> mean(x=1:10) #[1] 5.5
> x #Error: object 'x' not found
```
Here `x` is declared within the functions scope of the function (the `mean()` function), so it doesn’t exist in the user workspace. Now, let’s run the same piece of code with using the <- operator:
```
> mean(x <- 1:10)# [1] 5.5
> x # [1] 1 2 3 4 5 6 7 8 9 10
```
#### Vectors and atomic vectors
The basic data structure in R is the vector. Members of a vector are officially called components. There are four common types of atomic vectors: logical, integer, numeric (double), and character. Atomic vectors are usually created with `c()` function, short for _combine_:

```
vector_of_numerics <- c(1, 2.5, 4.5)
# Inspecting the structure
str(vector_of_numerics)
 num [1:3] 1 2.5 4.5
class(vector_of_numerics)
[1] "numeric"
```

With the `L` suffix, you get an integer rather than a double
```
vector_of_integers <- c(1L, 6L, 10L)
```
Use `TRUE` and `FALSE` (or `T` and `F`) to create logical vectors
```
vector_of_logicals <- c(TRUE, FALSE, T, F)
```

Use `"` to create a vector of strings
```
vector_of_characters <- c("these are", "some strings")
```

We retrieve values in a vector by declaring an index inside a single square bracket `[]` operator. For example, the following shows how to retrieve a vector member. Since the vector index is 1-based, we use the index position 3 for retrieving the third member. Unlike other programming languages, the square bracket operator returns more than just individual members. In fact, the result of the square bracket operator is another vector, and `s[3]` is a vector 'slice' containing a single member, the third one, `cc`.

```
s <- c("aa", "bb", "cc", "dd", "ee")
s[3]
[1] "cc"
```

If the index is negative, it would strip the member whose position has the same absolute value as the negative index. For example, the following creates a vector slice with the third member removed. If an index is out-of-range, a missing value will be reported via the symbol `NA`.

```
s[-3]
[1] "aa" "bb" "dd" "ee"

s[10]
[1] NA
```

#### Lists
Lists are different from atomic vectors because their elements can be of any type, including lists. You construct lists by using `list()` instead of `c()`:

```
x <- list(1:3, "a", c(TRUE, FALSE, TRUE), c(2.3, 5.9))
str(x)
> List of 4
$ : int [1:3] 1 2 3
$ : chr "a"
$ : logi [1:3] TRUE FALSE TRUE
$ : num [1:2] 2.3 5.9
```

Lists are sometimes called recursive vectors because a list can contain other lists. This makes them fundamentally different from atomic vectors. Lists are used to build up many of the more complicated data structures in R. For example, both data frames (described in data frames) and linear models objects (as produced by the `lm()` function) are lists.

#### Multi-dimensional array and matrices
Arrays are similar to matrices but can have more than two dimensions. A matrix is simply an array with 2 dimensions. All columns in a matrix must have the same mode (numeric, character, etc.) and the same length. To generate a `5 x 4` numeric matrix use the `matrix()` function. The function takes a vector of values, a value for a number of rows and columns and a number of optional arguments, such as `dimnames` which sets the row and column names.

```
y <- matrix(1:20, nrow=5,ncol=4)

cells <- c(1,26,24,68)
rnames <- c("R1", "R2")
cnames <- c("C1", "C2")
mymatrix <- matrix(cells, nrow=2, ncol=2, dimnames=list(rnames, cnames))
   C1 C2
R1  1 24
R2 26 68
```

The values `c(1,26,24,68)` are by default loaded into the matrix by columns first which are controlled by the `byrow` argument. When `byrow=TRUE` the values are loaded in by rows:

```
matrix(cells, nrow=2, ncol=2, dimnames=list(rnames, cnames), byrow=FALSE)
   C1 C2
R1  1 24
R2 26 68

matrix(cells, nrow=2, ncol=2, dimnames=list(rnames, cnames), byrow=TRUE)
   C1 C2
R1  1 26
R2 24 68
```

#### Data frames
A data frame is more general than a matrix, in that different columns can be of different data types (numeric, character, factor).

```
d <- c(1,2,3,4)
e <- c("red", "white", "red", NA)
f <- c(TRUE,TRUE,TRUE,FALSE)
mydata <- data.frame(d,e,f) 
```

We reference a data frame column with the double square bracket `[[]]` operator. For example, to retrieve the ninth column vector of the built-in dataset `mtcars`, we write `mtcars[[9]]`. We can retrieve the same column vector by its name or with the `$` operator. Yet another way to retrieve the same column vector is to use the single square bracket `[]` operator. We prepend the column name with a comma character, which signals a wildcard match for the row position.

```
mydata[[2]]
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
```

#### Data frame versus Matrix
A single row of a data frame is a one-row data frame, i.e. a list, not a vector. R won’t automatically treat data frame rows as vectors because a data frame's columns can be of different types. So converting them to a vector (which must be all of a single type) would be tricky to generalize. But if in your case you know all your columns are numeric (no characters, factors, etc), you can convert it to a numeric matrix yourself, using the `as.matrix()` function, and **then** treat its rows as vectors.

Create a simple data frame and an empty matrix of the same size
```
my.df <- data.frame(x=1:2, y=3:4)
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
[1] 2 2
```

Try assigning a row of my.df into a row of <code>my.matrix</code>
```
my.matrix[1,] <- my.df[1,]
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
NULL
```
The data structure `my.matrix` became a list! Convert `my.df` to a matrix first before assigning its rows into `my.matrix`.
```
my.matrix <- matrix(0, nrow=2, ncol=2)
> my.matrix[1,] <- as.matrix(my.df)[1,]
> my.matrix
     [,1] [,2]
[1,]    1    3
[2,]    0    0
> dim(my.matrix)
[1] 2 2
```

Now it works. Try using a row of `my.df` as input argument into a function that requires a vector, for example, stem-and-leaf-plot:
```
stem(my.df[1,])
Error in stem(my.df[1, ]) : 'x' must be numeric
```
Fails because `my.df[1,]` is a list, not a vector. Convert to a matrix before taking the row:

```
stem(as.matrix(my.df)[1,])

  The decimal point is at the |

  1 | 0
  1 |
  2 |
  2 |
  3 | 0
```
