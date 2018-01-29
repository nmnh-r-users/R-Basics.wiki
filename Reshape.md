Tidyr  

```R
longform <- gather(iris, key = flower_att, value = measurement, -Species) #or 1:4 (use all the columns except species)
```
spread(longform) need this to work (longform to wideform)	

