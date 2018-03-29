### Plot 
```R
x <- c(1, 3, 1, 2, 5, 1)
y <- c(1:10)
 
plot(x)
plot(x, type = “o”)
lines(y, type = “o”, col = “red”)
```
Exercise:
- Make the points triangles rather than circles.
- Make the lines dashed. 
- Create a title. Color it blue.
- Add a legend.
 
```R
data(iris)
pairs(iris)
```
What is the output of this function?

Exercise:
- What is the distribution of petal lengths? (hint: make a histogram)
- What is the spread of petal lengths per species? (hint: use a box plot)

## Polygons
```R
xx <- c(1:50)
yy <- rnorm(50)
n <- 50
hline <- 0

plot(yy ~ xx, type = "n", axes = FALSE, ann = FALSE)
polygon(c(xx[1], xx, xx[n]), c(min(yy), yy, min (yy)),
    col = "grey", border = NA)
lines(xx, yy)
```
Discuss:
- What do the arguments "axes" and "ann" do?

## Lattice
```R
require(lattice)
data(quakes)

depth.group <- equal.count(quakes$depth, number = 3, overlap = 0)
xyplot(lat ~ long | depth.group, data = quakes, pch = ".")

#change the layout
xyplot(lat ~ long | depth.group, data = quakes, pch = ".",
    layout = c(1, 3), aspect = 1, index.cond = list(3:1))
```
Explore:
- What are the ranges of each depth group?
