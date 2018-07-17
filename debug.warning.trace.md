### Description
Debug warning trace can be used to trace the lineage of the warnings a script produced (if a warning exists).

```{r}
debug.warning.trace(...)
```

***
### Parameters
`...` A number or list of numbers representing the error message(s) the function should return. To see the possibilities call the function with no argument passed.

### Return Value
If no parameters were passed to the function, a list of possible warnings will be returned. The number next to the warning is the number that should be passed to grab that lineage. If variables were passed to the function, a list of data frames is returned. Each data frame corresponds to the lineage of one of the warnings.

***
### Usage

A sample script:
```{r}
x <- 1
a <- 5
y <- 2
warning("This is a test")
b <- 4
z <- 3
c <- 6
cor(c(x, x), c(y, z))
```

Calling `debug.warning.trace()` on the sample script above would return the following:

```{r}
Possible results: 
                                                             
1            In  eval(annot, environ, NULL) :  This is a test
2 In  cor(c(x, x), c(y, z)) :  the standard deviation is zero

Pass the corresponding numeric value to the function for info on that warning
```

In order to examine the lineage of one of more of these errors, call `debug.warning.trace(1, 2)`:

```{r}
[[1]]
  script line                      code
1      0    4 warning("This is a test")

[[2]]
  script line                  code
1      0    1                x <- 1
2      0    3                y <- 2
3      0    6                z <- 3
4      0    8 cor(c(x, x), c(y, z))
```