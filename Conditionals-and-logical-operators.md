## Logical operators



## if... else...

The function `if()` evaluates a statement, whatever is in the parentheses.  If it is `TRUE`, it then continues to perform the actions following it in curly brackets.

```R
print("Start run of code.")
if(TRUE){
  print("This statement is true.")
}
if(FALSE){
  print("This statement is false.")
}
print("End run of code.")
```

### Exercise

We want to find out if any number in a vector (the first column of the R dataset `iris`) is greater than 7.  Here's my first attempt:

```R
if(iris[, 1] > 7){
  print("Found sepal length greater than 7.")
}else{
  print("Did NOT find sepal length greater than 7.")
}
```

Turn to a neighbor and discuss:
* What happened?  Did it work?
* What are some ways this can be improved on? (Try out some other approaches.)

Next, find out `which` elements in the first column are greater than 7.