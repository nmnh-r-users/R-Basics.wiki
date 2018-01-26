Indexing - [ ], [ , ], [ , , ], [[ ]]



## subset()

Subset lets you define portions

## merge()

Merge lets you create one data frame out of more than one data frame based on columns they have in common.

``` R

```

### Practice

Looks at the datasets `mtcars` and `iris`.  Try to `merge()` them.  Turn to a neighbor and discuss: what happened and why?


## cbind(), rbind(), data.frame(), t()


## Best practices

**The less you hard-code, the better.**

If you were interested in the "number of cylinders" column in the `mtcars` dataset, you have the option between:

```R
mtcars[, 2]
# aka the second column of the mtcars dataset

# or

mtcars$cyl
# aka the column called cyl of the mtcars dataset
```

The latter means, however, that if you rearrange your columns or delete certain columns, you will always recover the number of cylinders.