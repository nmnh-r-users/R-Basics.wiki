# Building a function

So far, we've been using functions that are built in to either R or the packages we've loaded.  However, you can write your own functions to make code way easier to run.  Remember that functions take *arguments* and return *values*.

There is a function called `function()` that let's you do this.  You give the function a name by assigning it to a variable.

```R
MyFunction <- function(name = "Joe Shmoe"){
  print(name)
  print("That's my name.")
}
```

So now `MyFunction()` runs just like any other function already built in.  Notice we had set a default value for the argument called "name".

```R
MyFunction()

MyFunction("Mary")
```

Naming a function: NameName
 
Structure of a function:
```R
MyFunction <- function( input.1, input.2,…){
 	if (#check inputs) {
      	stop(‘print error message’)
 	}
 	value.1 <- operation(input.1)
 	value.2 <- operation(input.2)
 	value.3 <- operation(input.1, input.2)
 	return(value.3)
}
```
All the things created inside of a function does not get saved (it all happens internally; temporary variables)

Example:
```R
NewMean <- function(data){
  if(is.vector(data)==F){
    stop(“data is not in vector format”)
  }
  if(is.numeric(data)==F){
    stop(“data is not numeric”)
  }
  sample.size <- NROW(data)
  total <- sum(data)
  mean.value <- total/sample.size
  return(mean.value)
}
```
how would you do this with the dataframe above?
NewMean(data[,1])
 
try it with the following test vectors:
```R
test.1 <- c(1, 2, 3, 1, 3, 4)
test.2 <- c(“one”, “two”, “three”, “one”, “three”, “four”)
test.3 <- matrix(c(1, 2, 3, 1, 3, 4), ncol = 2, nrow = 4)
```
### Exercise 
Now try it removing the following: vector error check, numeric error check, return line
Create a function to get the mean for each row of data
 
## Turning a loop into a function: 
```R
for(i in 1:length(occ)){
  print(sum(occ[i,]))
  for(j in 1:length(species)){
    print(occ[i,j])
  }
}
```
```R
function(data){
  for(i in 1:length(data)){
    x <- rownames(data) # why do we need to do this?
    print(sum(data[i,]))
    for(j in 1:length(x)){
 	print(data[i,j])
    }
  }
}  
```
