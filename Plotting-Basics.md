* [xy Plot](https://github.com/nmnh-r-users/R-Basics/wiki/Plotting-Basics#xy-plot)
* [Pairs](https://github.com/nmnh-r-users/R-Basics/wiki/Plotting-Basics#pairs)
* [Histogram](https://github.com/nmnh-r-users/R-Basics/wiki/Plotting-Basics#histogram)
* [Box plot](https://github.com/nmnh-r-users/R-Basics/wiki/Plotting-Basics#box-plot)

# xy Plot 
The general formula is y ~ x. This is useful annotation as it is used in the `lm()` and `anova()` functions as well.

```R
plot(Sepal.Length ~ Sepal.Width, data = iris)
```
> ### Exercise
> Use the help file to:
> - Make the points triangles rather than circles.
> - Make the lines dashed. 
> - Create a title.

We can add on linear regressions too:
```R
model.iris <- lm(Sepal.Length ~ Sepal.Width, data = iris)
abline(model.iris)
```

# Pairs
```R
pairs(iris)
```
> Discuss: What is the output of this function?

# Histogram
```R
hist(iris$Petal.Length)
```
> ### Exercise:
> - Log-transform the histogram

# Box plot
This is where factors come in handy!
```R
boxplot(Petal.Width ~ Species, data = iris)

# reorder so that it the opposite way
iris$Species <- factor(iris$Species, levels = c("virginica", "versicolor", "setosa"))
```
> ### Exercise:
> Get the minimum value, maximum value, range of values, and median value of petal widths for each species.