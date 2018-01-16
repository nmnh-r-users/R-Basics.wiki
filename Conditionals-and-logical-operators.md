## Logical operators

We discussed logical operators previously.  As a reminder, these allow you to create statements that result in TRUE or FALSE.

Common Logical Operators
<table>
<tr><td><</td><td>less than</td><td><=</td><td>less than or equal to</td></tr>
<tr><td>></td><td>greater than</td><td>>=</td><td>greater than or equal to</td></tr>
<tr><td>==</td><td>equals</td><td>!=</td><td>does not equal</td></tr>
<tr><td>|</td><td>or</td><td>&</td><td>and</td></tr>
</table>

## if... else...

The function `if()` evaluates a condition - whatever statement is inside the parentheses.  If it is `TRUE`, it then continues to perform the actions following it in curly brackets.

```R
print("Start run of code.")

if(TRUE){
  print("Our 'if' statement is true.")
}

if(FALSE){
  print("Our 'if' statement is false.")
}

print("End run of code.")
```

The `else` statement.  If the conditional is `FALSE`, then it performs the code following the curly bracket.  We can rewrite the above code block to:

```R
print("Start run of code.")

if(TRUE){
  print("Our 'if' statement is true.")
} else { # here we give the false condition some actions
  print("Our 'if' statement is false.")
}

print("End run of code.")
```

A combination `else if()` lets you list multiple conditions.


### Exercise

We want to find out if any number in a vector (the first column of the R dataset `iris`) is greater than 7.  Here's my first attempt:

```R
if(iris[, 1] > 7){
  print("Found sepal length greater than 7.")
} else {
  print("Did NOT find sepal length greater than 7.")
}
```

Turn to a neighbor and discuss:
* What happened?  Did it work?
* What are some ways this can be improved on? (Try out some other approaches.)

Next, find out `which` elements in the first column of the `iris` dataset are greater than 7.

## Best practices

Whenever you are trying to evaluate something, **always go back and check that it's working**.  You can do this by:
* using dummy data, especially to test the extremes
* using subsets of your real data, so you can go back and verify the output