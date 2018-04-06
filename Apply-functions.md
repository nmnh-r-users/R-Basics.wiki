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

occSums <- c()

for(i in 1:length(occ)){ # for each column...
  localSum <- sum(occ[i, ])
  occSums <- c(occSums, localSum)
}
```

Notice that the only way to save information in a for loop is to assign it to an external variable while inside the loop!  Loops
* do *not* inherently return a value
* will rewrite the variables inside the loop with each iteration

Apply functions automatically return the results of your function smooshed together.

General form:

`apply(x, MARGIN, FUN)`
* `x` is an array or matrix
* `MARGIN` has two values: 1, which performs over all rows, and 2, which performs over all columns (and `c(1, 2)` performs over rows and columns)
* `FUN` is the function to be applied

The for loop above can be rewritten as:
```R
occSums <- apply(occ, MARGIN = 2, FUN = sum)
```

The returned value is the simplest (lowest dimensional) data structure R can manage.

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






Other `apply`-family functions:
```R
lapply() #output is a list; extremely helpful when making aggregations
	from multiple dataframes or model outputs
lapply(data, "[", ,2]
```


# Extensions of `apply()`

There are lots of different variations of apply functions.  Pick which one fits the format of the object your are attempting to analyze (e.g., `apply()` works across rows or columns in a data frame, `lapply()` works across each element in a list).


