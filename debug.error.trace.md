### Description
Debug error trace can be used to trace the lineage of an error message (if an error exists), returning the lines that led up to a script's stopping. It can also query Stack Overflow for similar errors and provide the user the option to open one of the similar questions in the browser.

```{r}
debug.error.trace(stack.overflow = F)
```

***
### Parameter
`stack.overflow` If TRUE, the error message is automatically searched for on Stack Overflow. Default is FALSE.

### Return Value
A data frame with all the lines that led to an error's creation. If `stack.overflow = T`, returns a list of Stack Overflow queries.

***
### Usage

A sample script:
```{r}
x <- 1
a <- 5
y <- 2
x <- b + y
```