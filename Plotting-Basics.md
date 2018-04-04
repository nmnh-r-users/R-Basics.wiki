### Basic Plot 
The general formula is y ~ x. This is useful annotation as it is used in the lm() and anova() functions as well.

```R
> model.iris <- lm(Sepal.Length ~ Sepal.Width, data = iris)
> plot(Sepal.Length ~ Sepal.Width, data = iris)
> abline(model.iris)
```
> ### Exercise: (using the help file)
> - Make the points triangles rather than circles.
> - Make the lines dashed. 
> - Create a title. Color it blue.
> - Add a legend.
> - Make a horizontal line

## Pairs
```R
> pairs(iris)
```
> Discuss: What is the output of this function?

## Histograms
```R
> hist(iris$Petal.Length)
```
> ### Exercise:
> - Log transform the histogram

## Box Plots
This is where factors come in handy!
```R
boxplot(Petal.Width ~ Species, data = iris)

#reorder so that it the opposite way
iris$Species <- factor(iris$Species, levels = c("virginica", "versicolor", "setosa"))
```
> ### Exercise:
> What is the spread of petal widths per species?
> What is the median petal width per species?