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
