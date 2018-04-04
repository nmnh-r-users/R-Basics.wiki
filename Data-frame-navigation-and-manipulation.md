* [Advanced indexing](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#advanced-indexing)
* [Advanced names](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#advanced-names)
* [Subsetting](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#subsetting)
* [Merging](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#merging)
* [Scripting best practices](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#scripting-best-practices)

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

More often than not, you'll load in a dataset that is much larger than what you want to work with.

There are a number of different ways to cut it down in size based off of a set of criteria you define.

### `which()`

We talked [earlier](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#advanced-indexing) about giving ranges of numbers.  You can use the function `which()` to come up with a series of numbers corresponding to the positions of `TRUE`s when a conditional statement in the parentheses is evaluated.

While some other methods may seem more straightforward, having indices of `TRUE`s lets you further pick and choose which ones you want to keep by applying more criteria (see the exercise problem).

```R
ten <- c(5, 1, 81, 9, 46, 17, 2, 5, 43, 23)

#return the positions that match
which(ten < 10)

# return what those values are by using those positions as indices
ten[which(ten < 10)]
```

> ### Exercise
> 
> Subset `iris` down to the first 3 rows that have Sepal.Length greater than 7.  Yeah, there's a couple of steps here.  Give it a shot.  Talk to your neighbor.

### `T` or `F`

Remember, `TRUE` and `FALSE` can essentially be used to turn on and off certain rows or columns.  If you supply a vector of instead of specific row or column numbers, it will return only those designated as `TRUE`.

```R
# returns a vector of logicals
mtcars$carb == 4

# use that vector to turn on and off rows
mtcars[mtcars$carb == 4, ]

```

> ### Exercise
> 
> Subset `iris` to only rows representing Species that are NOT "versicolor".

### `subset()`

The function `subset()` can be used directly to subset a data frame using logical statements and/or to select columns to keep.

```R
# notice you don't need to repeat the data frame name when you call up a column here
versicolor <- subset(iris, Species == "versicolor")
```

> ### Exercise
> 
> Subset the data frame `iris` down to only those rows where the Sepal.Length is greater than 7 and Sepal.Width is less than or equal to 3.

# Merging

Merge lets you create one data frame out of more than one data frame based on columns they have in common.  It will automatically detect columns two data frames (provided as arguments `x` and `y`) have in common.  However, you can tell it to only merge according to specific columns (provided as the argument `by`).  If columns have different names but you know you want to merge them, you can tell it which columns to use (provided as arguments `by.x` and `by.y`).

```R
merge(fakedat1, fakedat2, by = "ColumnInCommon")

# columns with genus names are fakedat1$Genus and fakedat2$genus
# but you know you want to merge them using genus name
merge(fakedat1, fakedat2, by.x = "Genus", by.y = "genus")
```

> ### Exercise
> 
> 1. Looks at the datasets `mtcars` and `iris`.  Try to `merge()` them. Turn to a neighbor and discuss: what happened and why?
> 2. Try to merge `iris` and `fake.iris`. Turn to a neighbor and discuss: what happened and why?


# Scripting best practices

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