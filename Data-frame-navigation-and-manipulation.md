* [Advanced indexing](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#advanced-indexing)
* [Advanced names](https://github.com/nmnh-r-users/R-Basics/wiki/Data-frame-navigation-and-manipulation#advanced-names)

# Names

Every dimension in a data structure can have assigned names.  For a data frame, the columns usually have informative names (e.g., site) while the rows may have names (e.g., species) or simply numbers indicating the row number.

You can assign names from the get-go when you create an object.

```R
# example in one dimension (vector)
ages <- c(Amy = 22, Brian = 29, Chris = 23)

# example in two dimensions (data frame)
people <- data.frame(first = c("Amy", "Brian", "Chris"),
                     last = c("Douglas", "Evans", "Farmer"),
                     age = c(22, 29, 23))
```

There are a number of functions that can be used to both (1) view the names associated with the dimensions of your data structure and (2) rename parts of your data frame:

* `names()`
* `rownames()`
* `colnames()`
* `dimnames()`
* and there are probably more...

## Viewing names

By simply running the function on the object, you can see what names are already assigned to it.

```R
rownames(iris)
names(iris)
dimnames(iris)

iris.names <- names(iris)
iris.names
```

## Assigning names

Notice the output of the above mentioned family of functions outputs a *vector* of names for each dimension.  We can reverse this by replacing that function's value with another vector!

```R
names(hey.you)
# should return a vector:
# [1] "X1.26"   "letters" "words" 

names(hey.you) <- c("numbers", "alphabet", "words")

hey.you
names(hey.you)
```

# Advanced indexing

Remember we used brackets to find information previously, with the number of brackets and commas reflecting the data structure, e.g. [ ], [ , ], [ , , ], [[ ]].

Leaving information in the brackets empty returns all matches.  So, defining just the row number but not the column number, like in `df[3, ]`, returns only row three but all the columns.

You can also return a range in some dimension, like rows 15 to 22.

```R
# return rows 15 through 22 of mtcars
mtcars[15:22, ]

# return the 5th and 9th columns of mtcars
mtcars[, c(5, 9)]
```


Similarly, you can recall multiple lines


# Advanced names

The nice thing about data frames is that each column (which, remember, is a vector!) has a name.  You can isolate the column just by the name using the dollar sign (`$`).

So

```R
mtcars[, 2]
```
is the same as
```R
mtcars$cyl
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

# Subsetting

Subset lets you define portions

There are a number of different ways to do this.

### T or F

### Which
Exercise: what does the which function do?

```R
#Find the location of the petals with width of 2.0.
#Which species are these?

#Find the maximum and minimum petal widths.
```

### subset()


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
```

The latter means, however, that if you rearrange your columns or delete certain columns, you will always recover the number of cylinders.  In other words, it's way more flexible to changes you make in your code minutes, hours, months down the line that may rearrange your data structure.