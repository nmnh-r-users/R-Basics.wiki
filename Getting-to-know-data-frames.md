* [Loading a data frame](https://github.com/nmnh-r-users/R-Basics/wiki/Getting-to-know-data-frames/_edit#loading-a-data-frame)
* [Data frame behavior](https://github.com/nmnh-r-users/R-Basics/wiki/Getting-to-know-data-frames/_edit#data-frame-behavior)
* [Altering data frames](https://github.com/nmnh-r-users/R-Basics/wiki/Getting-to-know-data-frames/_edit#altering-data-frames)
* [Saving a data frame](https://github.com/nmnh-r-users/R-Basics/wiki/Getting-to-know-data-frames/_edit#saving-a-data-frame)

# Loading a data frame

R should *not* be used for data entry.  Most people use a spreadsheet tool (e.g., Microsoft Excel, Google Sheets) to enter data.  R is best used for cleaning, manipulating, analyzing, and visualizing data.

Once your dataset is ready, you can use `read.xxx()` to read it into the R environment.

``` R
> read.table("/some/path/example.txt", sep = "\t") # sep = "\t" indicates columns are separated by tabs 
> read.csv("/some/path/example.csv") # this is a shortcut function for read.table("/some/path/example.csv", sep = ",")
```

You'll notice all we need to give it is _any_ old path.  So this works too:

```R
> read.csv("https://people.sc.fsu.edu/~jburkardt/data/csv/letter_frequency.csv")
```

As does this:

```R
> read.csv("https://paleobiodb.org/data1.2/occs/list.txt?base_name=Cetacea&interval=Miocene&show=loc,class")
```

This is your gateway into APIs for large online databases!

> ### Exercise
> 
> Save the dataset [fake.iris.csv](https://raw.githubusercontent.com/nmnh-r-users/R-Basics/master/fake.iris.csv) into a folder in your "RCourse" folder called "datasets". Load it into R and store it as an object called `fake.iris` for later recall.

# Data frame behavior

The same way we used the function `list()` to create a list of objects, we can use `data.frame()` to create a data frame.  Remember, a data frame is essentially a bunch of vectors (which contain one type of data) stitched together into columns.

As a general note, R (being a high-level programming language) obscures a lot of the automatic decisions it makes.  The creation of data frames can illustrate this nicely.

> ### Exercise
> 
> Turn to a neighbor and discuss the **differences** between these four lines of code and their outputs:
> 
> ``` R
> > data.frame(1:5, letters, "hey")
> 
> > data.frame(1:26, letters, "hey")
> 
> > data.frame(1:26, letters, c("hey", "you"))
> 
> > data.frame(1:26, letters, words = c("hey", "you"))
> 
> ```

Seeing a data frame is great and all, but that doesn't let us _interact_ with it.

Let's save this last one as an object called `hey.you`, so we can call it up easily later on.

```R
> hey.you <- data.frame(1:26, letters, words = c("hey", "you"))
```

# Altering data frames

### `data.frame()`

As you've just seen, we can use the function `data.frame()` to build new data frames.  Before, we had done this by "data-framing" three vectors together.  You can also `data.frame()` data frames together.

```R
> data.frame(hey.you, hey.you)

# what's up with those column names?
```

### `cbind()` and `rbind()`

`cbind()` and `rbind()` are two functions that let you easily bind two data frames or vectors together to create new columns (`cbind()`) or new rows (`rbind()`).

```R
cbind(iris, "hey")
rbind(iris, "hey")

# note the warning when you try the rbind() line.  what's the problem?
```

> ### Example
> 
> Add a new column, called "sample", to the dataset `iris` assigning each row a random number between 1 and 3.  Store this new dataset as an object called `iris.sample`.

# Saving a data frame

First things first:

**NEVER OVERWRITE YOUR ORIGINAL DATASET.**

The great thing about having all of your dataset modifications and analyses in a script is that you have a record of all the alterations you've made to the original.  That means you can run your code and get the same resulting dataset at the end.  So, saving data frames should not be your top priority, until you need it for a table or publication.

That said, saving a data frame works the same way as reading one - this time with the functions `write.table()` and `write.csv()`.

Be careful including this in your script file - you likely will be running parts of your code over and over again, potentially overwriting a version you didn't mean to overwrite.  There are no confirmation dialog boxes or anything asking you if you are sure you want to write a table.