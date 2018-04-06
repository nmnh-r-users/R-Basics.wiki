The `apply()` family of functions can perform much like for loops, but streamlined.

Rather than iterating 

Apply functions are highly efficient for loops.  

Remember when we discussed loops that we used a for loop nested inside another for loop to print the contents of each cell to the console.  One updated what column we were in, another updated what row we were in.

```R
species <- letters[1:4]
local.1 <- rep(1, 4)
local.2 <- c(0, 0, 1, 0)
local.3 <- c(0, 0, 1, 1)
local.4 <- c(0, 1, 1, 0)
occ <- data.frame(local.1, local.2, local.3, local.4)
rownames(occ) <- species



for(i in 1:length(occ)){ # for each column...
  
}
```

These are used to apply a function(s) repeatedly over an array or matrix.

General form:

`apply(x, MARGIN, FUN)`
* `x` is an array or matrix
* `MARGIN` has two values: 1, which performs over all rows, and 2, which performs over all columns (and `c(1, 2)` performs over rows and columns)
* `FUN` is the function to be applied

Example:
apply(occ, MARGIN = 1, FUN = sum) #remember, R is case-sensitive

apply(occ,
```
Other `apply`-family functions:
```R
lapply() #output is a list; extremely helpful when making aggregations
	from multiple dataframes or model outputs
lapply(data, “[“, ,2]
```


# Extensions of `apply()`

There are lots of different variations of apply functions.  Pick which one fits the format of the object your are attempting to analyze (e.g., `apply()` works across rows or columns in a data frame, `lapply()` works across each element in a list).


