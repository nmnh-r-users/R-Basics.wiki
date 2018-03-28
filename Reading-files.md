# Loading a data frame

R should *not* be used for data entry.  Most people use a spreadsheet tool (e.g., Microsoft Excel, Google Sheets) to enter data.  R is best used for cleaning, manipulating, analyzing, and visualizing data.

Once your dataset is ready, you can use `read.xxx()` to load it into the R environment.

``` R
> read.csv("example.csv")
> read.table("example.txt", sep = "\t")
```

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

# Building data frames

