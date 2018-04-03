We've talked about [indexing](https://github.com/nmnh-r-users/R-Basics/wiki/Variables-and-objects#indexing) previously.  Here we'll cover other ways to explore the structure and contents of your object (particularly, data frames).

# `names()` and `rownames()`

Every dimension in a data structure can have assigned names.  

These functions are useful for two reasons: (1) calling on these functions gives you the names of the columns or rows of your data frame, which is useful to call upon a column by name rather than a number; (2) these functions are useful in renaming column names.

## Viewing names



```R
rownames(iris)
names(iris)
```

Exercise:
What is the 4th row name?
Add more description, such as ".mm", to the ends of the first four columns.

## Assigning names


# `str()`

Objects, especially outputs from functions that perform a number of tasks, can be complex - they can be incredibly large and/or contain nested lists and/or consist of multiple dimensions.

(For example, objects with the class `multiPhylo` may contain a list of multiple phylogenetic trees, where each one of those trees is, in turn, a list containing data frames of taxon names, topology, branch lengths, etc.)

The function `str()` is great for exploring the structure and dimensions of your objects.

Let's go back to our list called `stuff`:

``` R
stuff <- list(c(66:101), "second", mtcars)

# try this:
str(stuff)
```
Let's create a new version of `stuff` called `stuff.named` that includes names for each component.

``` R
stuff.named <- list(numbers = c(66:101), word = "second", dat = mtcars)

# try this:
str(stuff.named)
```

> ### Exercise
> 
> The following line of code runs a linear regression of Sepal.Length and Sepal.Width in `iris`.
> 
> ```R
> # lm stands for linear model, ~ stands for "as a function of"
> lm(Sepal.Length ~ Sepal.Width, data = iris)
> ```
> 
> 1. Open the help file for `lm()` and take a look at what this function returns back to you (a.k.a. its **value**).
> 2. Assign the output of the above line of code to a variable called `model.iris` and check out the structure of that object.



# `head()` and `tail()`

`head()` and `tail()` are functions that let you view the beginning and the end of your objects (most types excepts lists).  Perhaps you are unsure if a dataset loaded in properly without formatting issues or if the transformation on your data frame or on a column worked - these functions are great for making sure your data look the way you want them to look.

### Exercise
What are the first 10 and last 10 elements of the list "stuff"?


# View()
View is useful for visualizing your data (for those of us not good at exploring data in the console). 

##Which
Exercise: what does the which function do?

```R
#Find the location of the petals with width of 2.0.
#Which species are these?

#Find the maximum and minimum petal widths.
```