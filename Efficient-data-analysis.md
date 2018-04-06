dplyr
example
```R
mean.data <- ddply(iris, ‘Species’, function(df){ #or ‘Species’
  avg <- mean(df$Sepal.Length)
  return(avg)
})

mean.data <- iris %>%
  group_by(Species) %>%
  summarise(avg = mean(Sepal.Width)) %>%
  as.data.frame
```

# "split-apply-combine"

```R
spp <- levels(iris$Species)

# create an empty vector to seed the data frame that will store values
spp.vals <- c()

for(i in 1:length(spp)){
  species.petal.w <- subset(iris, Species == spp[i])$Petal.Width
  spp.vals <- rbind(spp.vals, c(Species = spp[i],
                                min = min(species.petal.w),
                                max = max(species.petal.w),
                                range = range(species.petal.w),
                                median = median(species.petal.w)))
}
spp.vals
```

# Chaining

You can chain together functions using the `%.%` operator.  Essentially, the output of one line gets used as the first argument of the next line.

```R
mtcars %.% 
  group_by(cyl, am) %.%
  select(mpg, cyl, wt, am) %.%
  summarise(avgmpg = mean(mpg), avgwt = mean(wt)) %.%
  filter(avgmpg > 20)
```