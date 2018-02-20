ggplot2 is a widely used package for data visualization.

You can create in highly customizable plots with aesthetically pleasing defaults.

ggplot2 syntax functions much the same way as Adobe Illustrator - you build your plots layer by layer.

``` R
ggplot(data = iris, aes(x = Sepal.Length, y = Sepal.Width, colour = Species)) +
  geom_point() +
  geom_smooth(method = lm)
```