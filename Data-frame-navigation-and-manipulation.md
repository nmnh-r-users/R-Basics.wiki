* [Advanced indexing](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#advanced-indexing)
* [Advanced names](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#advanced-names)
* [Subsetting](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#subsetting)
* [Merging](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#merging)

# Advanced indexing

Remember we used brackets to find information previously, with the number of brackets and commas reflecting the data structure, e.g. `[ ]`, `[ , ]`, `[ , , ]`, `[[ ]]`.

### Ranges

Leaving information in the brackets empty returns all matches.  For example, defining just the row number of a data frame as 3 but leaving the column number blank like in
```R
mtcars[3, ]
```
returns only the third row but all the columns.

You can also return a range in some dimension by indicating multiple positions.

```R
# return rows 15 through 22 of mtcars and all columns
mtcars[15:22, ]

# return all rows but only the 5th and 9th columns of mtcars
mtcars[, c(5, 9)]
```

### Negatives

You can use negatives to define an index or a series of indices you want to exclude.

```R
# return all but rows 15 through 22 of mtcars and all columns
mtcars[-(15:22), ]

# what happens if we try to run it without parentheses?
mtcars[-15:22, ]

# return all rows and all columns of mtcars except the 5th and 9th columns
mtcars[, -c(5, 9)]
```

# Advanced names

The nice thing about having (informative) names is that you can actually refer to something by its name.  For example, if the columns of a data frame (which, remember, are vectors!) have names, you can isolate any column by using the dollar sign (`$`) followed by the column name.

So

```R
mtcars$cyl
```
can actually be used to call up
```R
mtcars[, 2]
```

You can also call columns by providing the name as a string in the brackets like
```R
mtcars[, "cyl"]
```
which is particularly useful if you are trying to pull multiple columns.
```R
mtcars[, c("cyl", "wt")]

# why do we need to concatenate them?
```

The ability to use the `$` does not apply just to column names - it applies to anything that has names, no matter how deeply nested.

```R
# using the list we made in the previous page

stuff.named$dat

stuff.named$dat$cyl
```

> ### Exercise
> 
> Let's go back to the output we saved from the linear regression of two variables in `iris`.  We called the output `model.iris`.
> 
> Extract the residuals of the fitted model and save them as a variable called `model.iris.resid`.


# Subsetting

Subset lets you define portions

There are a number of different ways to do this.  We talked [earlier](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#advanced-indexing) about giving ranges of numbers.

### `which()`
Exercise: what does the which function do?

```R
#Find the location of the petals with width of 2.0.
#Which species are these?

#Find the maximum and minimum petal widths.
```

### `T` or `F`

Remember, `TRUE` and `FALSE` essentially turn on and off certain

> ### Exercise
> 
> How do I subset `iris` to only rows representing Species that are not "versicolor"?

### `subset()`

The function `subset()` can be used directly to subset a data frame using logical statements and/or to select columns to keep.

> ### Exercise
> 
> Subset the data frame `iris` down to only those rows where the Sepal.Length is greater than 7 and Sepal.Width is less than or equal to 3.

# Merging

Merge lets you create one data frame out of more than one data frame based on columns they have in common.

merge()

``` R

```

> ### Exercise
> 
> 1. Looks at the datasets `mtcars` and `iris`.  Try to `merge()` them. Turn to a neighbor and discuss: what happened and why?
> 2. Try to merge `iris` and `fake.iris`. Turn to a neighbor and discuss: what happened and why?


# Best practices

**The less you hard-code, the better.**

If you were interested in the "number of cylinders" column in the `mtcars` dataset, you have the option between:

```R
mtcars[, 2]
# aka the second column of the mtcars dataset

# or

mtcars$cyl
# aka the column called cyl of the mtcars dataset
# (also mtcars[, "cyl"])
```

The latter means, however, that if you rearrange your columns or delete certain columns, you will always recover the number of cylinders.  In other words, it's way more flexible to changes you make in your code minutes, hours, months down the line that may rearrange your data structure.