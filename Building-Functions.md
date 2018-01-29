## Building a function

NOTE refer back to Day 2 conditionals and logical operators (if...else…)
 https://github.com/nmnh-r-users/R-Basics/wiki/Conditionals-and-logical-operators#practice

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
now try it removing the following: vector error check, numeric error check, return line)
 
Exercise: Create a function to get the mean for each row of data
 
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
