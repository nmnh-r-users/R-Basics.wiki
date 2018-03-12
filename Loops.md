## Loops are useful for repetitive code.
 
### For
Let’s say you want to repeat some sequence, such as:
```R
print(paste(“I have lived in DC for”, 2, “years”))
print(paste(“I have lived in DC for”, 3, “years”))
print(paste(“I have lived in DC for”, 4, “years”))
```
We can streamline this code – and modify it for later use – using a ‘for loop’
```R
for(age in 2:4){
  print(paste(“I have lived in DC for”, age, “years))
}
```
To modify for later use:
```R
x <- c(2:4)
for(age in 1:lenght(x)){ 
  print(paste(“I have lived in DC for”, x[i], “years)) 
}
```
or
```R
x <- c(2:4)
for(age in x){
  print(paste(“I have lived in DC for”, x, “years)) 
}
```
### Practical example
```R
#dataframe with species and occurrences
species <- letters[1:4]
local.1 <- rep(1, 4)
local.2 <- c(0,0,1,0)
local.3 <- c(0,0,1,1)
local.4 <- c(0,1,1,0)
occ <- data.frame(local.1, local.2, local.3, local.4)
rownames(occ) <- species
 
a.occ <- sum(occ[1,])
b.occ <- sum(occ[2,])
c.occ <- sum(occ[3,])
d.occ <- sum(occ[4,])
 
for(i in 1:length(occ)){ #length of a df gives # of columns
  print(sum(occ[i,]))
}
 
rowSums(occ)
```
### Next
'next' is useful if you want to omit certain data, like NAs or rainy days, to inspect/visualize data, subset data, or control flow. 
```R
#e.g., you only want results for species with more than one observation
for (i in 1:length(data)) {
  if (sum(occ[i,]) == 1){
    next  #ends reading the loop & goes to the next [i] in the sequence
  }
  print(sum(occ[i,]))
}
```
### While
Similarly, ‘while’ is useful for evaluating specific parts of your data. As long as the condition is fulfilled, the loop continues. ALWAYS WRITE A WAY TO END THE WHILE LOOP. OR ELSE. IT. GOES. ON. FOREVER.
```R
i = 2 #initial value
while(i < 1000) {
  print(i)
i = i^2 #squares i each iteration
}
```
Nested loops: allow you to go cell by cell (rows: i; columns: j)
```R
#call a cell from your dataframe, e.g., occ[i,j]
occ[1,2]
>> 0
 
for(i in 1:length(occ)){
  print(sum(occ[i,]))
  for(j in 1:length(species)){
    print(data[i,j])
  }
}	
```
What is the output?  Discuss.
