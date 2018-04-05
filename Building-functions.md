# Building a function

So far, we've been using functions that are built into either R or the packages we've loaded.  However, you can write your own functions to make code way easier to run.  Remember that functions take *arguments* and return *values*.

There is a function called 'function()' that lets you do this.  You give the function a name by assigning it to a variable.
Inside the function, you must define the arguments (just like in the functions you've already encountered). 
To get an output, the objects within the function must be returned using return().

The basic form of a function is:
```R
myfunction <- function(arg1, arg2, ... ){
statements #saved to an object
return(object)
}
```
All the things created inside of a function does not get saved (it all happens internally; temporary variables)

Example:
```R
square.it <- function(x) { #x is the argument
    square <- x * x #square is the object
    return(square) #return the object
}
# Try it!
# Can you use a vector in this function? What would you need to change?
```

### Exercise 
> Turn the following loop into a function:
> ```R
> for(i in 1:length(occ)){
>   print(sum(occ[i,]))
>   for(j in 1:length(species)){
>     print(occ[i,j])
>   }
> }
```
