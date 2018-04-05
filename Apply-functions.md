The `apply()` family of functions perform much like for loops, but with added features.

Rather than iterating 

Apply functions are highly efficient for loops.  

There are lots of different variations of apply functions.  Pick which one fits the format of the object your are attempting to analyze (e.g., `apply()` works across rows or columns in a data frame, `lapply()` works across each element in a list).


These are used to apply a function(s) repeatedly over an array or matrix.
General form:
apply(x, MARGIN, FUN)
-x is an array or matrix
-margin has two values: 1, which performs over all rows, and 2, which performs over all columns
-fun is the function to be applied
Example:
```R
apply(occ, MARGIN = 1, FUN = sum) #remember, R is case-sensitive
```
Other `apply`-family functions:
```R
lapply() #output is a list; extremely helpful when making aggregations
	from multiple dataframes or model outputs
lapply(data, “[“, ,2]
```
