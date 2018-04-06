The `apply()` family of functions are streamlined ways of performing iterative sets of actions.

Remember when we discussed loops, we updated some variable (defined in the `for()` function) and re-ran the same code block (`{ }`) with the updated variable over and over again?

An attempt to calculate (and write to a variable!) would look something like this:

```R
species <- letters[1:4]
local.1 <- rep(1, 4)
local.2 <- c(0, 0, 1, 0)
local.3 <- c(0, 0, 1, 1)
local.4 <- c(0, 1, 1, 0)
occ <- data.frame(local.1, local.2, local.3, local.4)
rownames(occ) <- species

occSums <- c()

for(i in 1:length(occ)){ # for each column...
  localSum <- sum(occ[i, ])
  occSums <- c(occSums, localSum)
}
```

Notice that the only way to save information in a for loop is to assign it to an external variable while inside the loop!  Loops
* do *not* inherently return a value
* will rewrite the variables inside the loop with each iteration

`apply()` and related functions automatically return the results of your function smooshed together into one object.

General form:

`apply(x, MARGIN, FUN)`
* `x` is an array or matrix
* `MARGIN` you designate as 1 (to say to iterate over each row), 2 (to say to iterate over each columns), or `c(1, 2)` (to say to iterate over both rows and columns aka every cell)
* `FUN` is the function to be applied

The for loop above can be rewritten as:
```R
occSums <- apply(occ, MARGIN = 2, FUN = sum)
```
The returned value is the simplest (lowest dimensional) object R can manage to make given the structure of the results from each iteration.

> ### Exercise
> Try out the following example, where we're trying to keep in each column only its unique values.
> 
> ```R
> people1 <- data.frame(first = c("Amy", "Brian", "Brian"),
>                      last = c("Douglas", "Douglas", "Farmer"),
>                      age = c(29, 29, 23))
> 
> people2 <- data.frame(first = c("Amy", "Brian", "Chris"),
>                      last = c("Douglas", "Douglas", "Farmer"),
>                      age = c(29, 29, 23))
> 
> apply(people1, MARGIN = 2, FUN = unique)
> apply(people2, MARGIN = 2, FUN = unique)
> ```
> Turn to a neighbor and discuss what happened when you tried to apply unique to each data frame and why it happened.

# Applying custom functions

`apply()` illustrates why building your own custom functions is so incredibly useful.  A custom function could contain any number of manipulations, filters, adjustments you want.  When put into function form, we can then apply it quickly across flexible divisions of your data structure.

Let's imagine I want both the sum and the mean of every column in a data frame.

```R
customFun <- function(vector){
  c(sum = sum(vector), mean = mean(vector))
}

# test that it works
customFun(c(2,4,5,1,1,11))

apply(occ, MARGIN = 2, FUN = customFun)
```



Other `apply`-family functions:
```R
lapply() #output is a list; extremely helpful when making aggregations
	from multiple dataframes or model outputs
lapply(data, "[", ,2]
```


# Extensions of `apply()`

There are lots of different variations of apply functions.  Pick which one fits the format of the object your are attempting to analyze (e.g., `apply()` works across rows or columns in a vector, matrix, or data frame, `lapply()` works across each element in a list).

```R
stuff <- list(c(66:101), "second", mtcars)

# find the length of each element in the list called stuff
lapply(stuff, FUN = length)
```
