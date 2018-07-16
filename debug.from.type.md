### ***GOING TO BE REMOVED***

### Given a variable name and type, debug.from.type returns the lines where the variable is that type.

***

A sample script:
```{r} 
x <- data.frame(1:5, 6:10)
y <- 2
z <- 3 + y
y <- "a test"
j <- list("another test", 5L, 6.5)
warning.trace <- function(x, forward = F) {
  return(df1)
}
source("./inst/testdata/test3.R")
```

Calling `debug.from.type("y", "numeric")` will return the following:

```{r}
  line   code
1    2 y <- 2
```

Alternatively, `debug.from.type("y", "character")` would return:

```{r}
  line          code
1    4 y <- "a test"
```

