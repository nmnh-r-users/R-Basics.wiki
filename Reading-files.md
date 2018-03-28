Save [seed_production.csv]() and [seed_production.txt]() into a folder in your "RCourse" folder called "datasets"

# Loading a data frame

R should *not* be used for data entry.  Most people use a spreadsheet tool (e.g., Microsoft Excel, Google Sheets) to enter data.  R is best used for cleaning, manipulating, analyzing, and visualizing data.

Once your dataset is ready, you can use `read.xxx()` to load it into the R environment.

``` R
> read.table("/some/path/example.txt", sep = ",")
> read.csv("/some/path/example.csv") # this is a shortcut function for the above
```

You'll notice all we need to give it is _any_ old path.  So this works too:

```R
> read.csv("https://people.sc.fsu.edu/~jburkardt/data/csv/letter_frequency.csv")
```

As does this:

```R
> read.csv("https://paleobiodb.org/data1.2/occs/list.txt?base_name=Cetacea&interval=Miocene&show=loc,class")
```

This is how you can access APIs for large online databases.

# Getting to know data frames

The same way we used the function `list()` to create a list of objects, we can use `data.frame()` to create a data frame.  Remember, a data frame is essentially a bunch of vectors (which contain one type of data) stitched together into columns.

### Practice

Turn to a neighbor and discuss the **differences** between these four lines of code and their outputs:

``` R
> data.frame(1:5, letters, "hey")
> data.frame(1:26, letters, "hey")
> data.frame(1:26, letters, c("hey", "you"))
> data.frame(1:26, letters, words = c("hey", "you"))
```

# Altering data frames

## cbind(), rbind(), data.frame(), t()