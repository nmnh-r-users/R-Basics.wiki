Loops are useful for repetitive code.
 
## ‘for loop’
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
age <- c(2:4)
for(age in 1:length(age)){
  print(paste(“I have lived in DC for”, age[i], “years))
}
```

Practical example:

```R 
#dataframe with species and occurrences
species <- paste(letters[1:4])
local.1 <- rep(1, 4)
local.2 <- c(0,0,1,0)
local.3 <- c(0,0,1,1)
local.4 <- c(0,1,1,0)
data <- as.data.frame(cbind(local.1, local.2, local.3, local.4))
rownames(data) <- species
 
a.occ <- sum(data[1,])
b.occ <- sum(data[2,])
c.occ <- sum(data[3,])
d.occ <- sum(data[4,])
 
for(i in 1:length(data)){ #length of a df gives # of columns
	print(sum(data[i,]))
}
 
rowSums(data)
```

## Next
‘next’ is useful if you want to omit certain data, like NAs or rainy days, to inspect/visualize data, subset data, or control flow.
             	
e.g., you only want results for species with more than one observation

```R
for (i in 1:length(data)) {
  if (sum(data[i,]) == 1){
    next
    }
  print(sum(data[i,]))
}
```

## While
Similarly, ‘while’ is useful for evaluating specific parts of your data. As long as the condition is fulfilled, the loop continues.
 
```R
i = 2 #initial value
while(i < 1000) {
  print(i)
i = i^2 #squares i each iteration
}
```
 
Nested loops: allow you to go cell by cell

```R
Rows: i
Columns: j
 
#call a cell from your dataframe, e.g., data[i,j]
data[1,2]
>> 0

for(i in 1:length(data)){
  print(sum(data[i,])) #gives row sums
  for(j in 1:length(species)){
  print(sum(data[,j])) #gives column sums
}
}
```