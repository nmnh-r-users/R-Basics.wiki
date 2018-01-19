We've talked about [indexing](https://github.com/nmnh-r-users/R-Basics/wiki/Variables-and-objects#indexing) previously.  Here we'll cover other ways to explore the structure and contents of your object (particularly, data frames).

## `str()`

Objects, particularly outputs from functions that perform a number of tasks, can be complex - they can be incredibly large and/or contain nested lists and/or consist of multiple dimensions.

(For example, objects with the class `multiPhylo` may contain a list of multiple phylogenetic trees, where each one of those trees is in turn a list containing data frames of taxon names, topology, branch lengths, etc.)

The function `str()` is great for exploring the structure and dimensions of your objects.

Let's go back to our list called `stuff`:

``` R
stuff <- list(c(66:101), "second", mtcars)

# try this:
str(stuff)
```

## `head()` and `tail()`

## `names()` and `rownames()`

## View()