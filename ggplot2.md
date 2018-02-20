ggplot2 is a widely used package for data visualization.

You can create in highly customizable plots with aesthetically pleasing defaults.

ggplot2 syntax functions much the same way as Adobe Illustrator - you build your plots layer by layer.

First, initialize a new plot with the function `ggplot()`.  Often, this function is used to define shared defaults for all the other layers - for example, what dataset to reference or what should be used as your x and y coordinates.

``` R
ggplot()

# let's use the iris dataset for our plot
ggplot(data = iris)
```

``` R
# no color grouping
ggplot(data = iris, aes(x = Sepal.Length, y = Sepal.Width)) +
  geom_point() +
  geom_smooth(method = lm)

# color points by groups defined by Species
ggplot(data = iris, aes(x = Sepal.Length, y = Sepal.Width)) +
  geom_point(aes(colour = Species)) +
  geom_smooth(method = lm)

# color anything that can be grouped by Species
ggplot(data = iris, aes(x = Sepal.Length, y = Sepal.Width, colour = Species)) +
  geom_point() +
  geom_smooth(method = lm)
```
There's two kinds of objects you can add to a plot: "geom" and layers that affect the overall look.