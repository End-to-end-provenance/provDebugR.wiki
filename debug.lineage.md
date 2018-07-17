### Description
Debug.lineage is a function that finds connections that variables have with each other and will return a variable's forward or backward connections. 

Debug lineage, when given variable names, returns their lineage, either forwards or backwards.

```{r}
debug.lineage(..., forward = F)
```
***

### Parameters

`...` Variables to find the lineage for. Can be single elements or vectors/lists.

`forward` Determines whether to look for lineage forward (if set to T) in the script or backward (if set to F).

### Return Value

Returns one of two things. If no parameters were passed to the function then a vector of possible variables will be returned. If variables were passed to the function then a list of data frames is returned. Each data frame corresponds to one of the variables. The names of the list will correspond to the variable passed. 

Examples: 

The variable name `"x"` is passed to the function. The function will return a `list` object with a single element. That element will be named `x` and will contain a single `data.frame`.  

The function is called in the following way, `debug.lineage("x", list("y","z"))`. The function will return a `list` object of three elements. The first will be a `data.frame` named `x`. The second will be a `data.frame` named `y`. The third will be a `data.frame` named `z`. 

***

### Usage
Given the following script:
```{r}
x <- 1
foo <- "bar"
a <- x + 2
bar <- "foo"
z <- a * 7
```
running `debug.lineage("z")`
produces the following,
```{r}
$z
  script line       code
1      0    1     x <- 1
2      0    3 a <- x + 2
3      0    5 z <- a * 7
```

`debug.lineage(list("z", "a"))` or `debug.lineage("z", "a")` produces the following,
```{r}
$z
  script line       code
1      0    1     x <- 1
2      0    3 a <- x + 2
3      0    5 z <- a * 7

$a
  script line       code
1      0    1     x <- 1
2      0    3 a <- x + 2
```

Finally, `> debug.lineage("x", forward = T)` produces the following,
```{r}
$x
  script line       code
1      0    1     x <- 1
2      0    3 a <- x + 2
3      0    5 z <- a * 7
```