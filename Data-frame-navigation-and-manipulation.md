Indexing - [ ], [ , ], [ , , ], [[ ]]

subset()

merge()

cbind(), rbind(), data.frame(), t()


## Best practices

The less you hard-code, the better.

If you were interested in the "number of cylinders" column in the `mtcars` dataset, you have the option between:

```R
mtcars[, 2]

# or

mtcars$cyl
```

The latter means, however, that if you rearrange your columns or delete certain columns, you will always recover the number of cylinders.