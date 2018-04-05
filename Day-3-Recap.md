# Day 3 exercises
```R
#reading in dataframes from a website (API)
WHALES <- read.csv("https://paleobiodb.org/data1.2/occs/list.txt?base_name=Cetacea&interval=Miocene&show=loc,class")

#set working directory
setwd("~/Desktop/RCourse/datasets")

#reading in dataframes
fake.iris <- read.csv("fake.iris.csv", header = TRUE)
fake.iris

#what are the differences between these four dataframes?
?data.frame
data.frame(1:5, letters, "hey")
data.frame(1:26, letters, "hey")
data.frame(1:26, letters, c("hey", "you"))
hey.you <- data.frame(1:26, letters, words = c("hey", "you"))

## altering dataframes
data.frame(hey.you, hey.you)

cbind(iris, "hey")
rbind(iris, "hey") #got an NA for last column because they are factors

#add a new column called "sample" with random numbers between 1 and 3
?runif
?sample

num <- sample(1:3, 150, replace = TRUE)
num
iris.sample <- cbind(iris, sample = num)
iris.sample

?write.csv
#write.csv(iris.sample, "iris.sample.csv")

getwd()

ages <- c(Amy = 22, Brian = 29, Chris = 23)
ages


people <- data.frame(first = c("Amy", "Brian", "Chris"),
                     last = c("Douglas", "Evans", "Farmer"),
                     age = c(22, 29, 23))
people

data.frame(first = c("Amy", "Brian", "Chris"),
           last = c("Douglas", "Evans", "Farmer"),
           ages)

names(iris)

colnames(iris)
rownames(iris)

names(hey.you)

names(hey.you) <- c("numbers", "alphabet", "words")
hey.you

# rename just the second column of hey.you back to letters
names(hey.you)[2] <- "letters"
hey.you


# rename the list elements: numbers, word, dat
stuff.named <- list(c(66:101), "second", mtcars)

# rename by modifying the list building function
stuff.named <- list(numbers = c(66:101), word = "second", dat = mtcars)
stuff.named

# rename after the fact
stuff.named <- list(c(66:101), "second", mtcars)
names(stuff.named) <- c("numbers", "word", "dat")
stuff.named

str(stuff.named)
str(2)



model.iris <- lm(Sepal.Length ~ Sepal.Width, data = iris)
?lm

str(model.iris)

head(iris)

# first ten rows of mtcars
?head
head(mtcars, n = 10)

# last ten rows of mtcars
tail(mtcars, n = 10)

head(stuff.named, n = 2)

View(stuff.named)


mtcars[3, ]

mtcars[15:22, ]

mtcars[c(5, 9), ]


mtcars[, -1:-30]

mtcars[, -1:2]

mtcars$cyl

mtcars[, 2]

mtcars[, c("cyl", "wt")]

stuff.named$dat$mpg
str(stuff.named)


# get the residuals from model.iris
str(model.iris)

model.iris$xl


model.iris.resid <- model.iris$residuals
model.iris.resid


ten <- c(5, 1, 81, 9, 46, 17, 2, 5, 43, 23)
ten

ten < 10
which(ten < 10)

ten[which(ten < 10)]


# first three rows of iris that have Sepal.Length greater than 7

#head()
head(which(iris$Sepal.Length > 7), n = 3)

#brackets
stored.thing <- which(iris$Sepal.Length > 7)[1:3]
stored.thing


iris[stored.thing, ]

iris[which(iris$Sepal.Length > 7)[1:3], ]



mtcars$carb == 4

mtcars[mtcars$carb == 4, ]


# subset iris to everything BUT versicolor

# method 1
iris[iris$Species != "versicolor", ]

# method 2
iris[!(iris$Species == "versicolor"), ]

# method 3
iris[iris$Species == "virginica" | iris$Species == "setosa", ]

?subset
versicolor <- subset(iris, Species == "versicolor")
versicolor

# select a column to keep (only Sepal.Length)
versicolor <- subset(iris, Species == "versicolor", select = "Sepal.Length")
versicolor

# subset iris so that Sepal.Length is greater than 7
# and Sepal.Width is less than or equal to 3

subset(iris, Sepal.Length > 7 & Sepal.Width <= 3)

?merge
merge(mtcars, iris)
head(mtcars)
head(iris)
#what happens? For each row in mtcars, matches every line in iris. So, each line is unique.

merge(iris, fake.iris)
# what happens? Merges based on species
```
# Day 3 practice problems
```R
#set working directory
#import data
data(mtcars)

#number of cars with cylinders more or same 6
mtcars$cyl >= 6
length(which(mtcars$cyl >= 6))
length(mtcars$cyl[mtcars$cyl >= 6])

#subset dataframe to only car with 8 cylinders
mtcars.2 <- mtcars[which(mtcars$cyl == 8), ]
mtcars.2 <- subset(mtcars, mtcars$cyl == 8)
mtcars.2

str(mtcars.2)
length(rownames(mtcars.2))
nrow(mtcars.2)

mean(mtcars.2$mpg)
mean(mtcars$mpg[which(mtcars$cyl == 8)])
```