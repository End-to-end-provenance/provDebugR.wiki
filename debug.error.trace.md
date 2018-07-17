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

Calling `debug.error.trace()` on the sample script above would return the following:

```{r}
Your Error: Error in eval(annot, environ, NULL): object 'b' not found 
  script line       code
1      0    3     y <- 2
2      0    4 x <- b + y
```

In order to search Stack Overflow for similar errors, set `stack.overflow = T`. For example, `debug.error.trace(stack.overflow = T)` would return:
```{r}
Your Error: Error in eval(annot, environ, NULL): object 'b' not found 
[1] "Object not found error with ddply inside a function"                
[2] "Error in eval(expr, envir, enclos) : object not found"              
[3] "data.table throws &quot;object not found&quot; error"               
[4] "Object not found error with ggplot2"                                
[5] "Data object not found when deploying shiny app"                     
[6] "ggplot object not found error when adding layer with different data"

Choose a numeric value that matches your error the best or q to quit: 
2
  script line       code
1      0    3     y <- 2
2      0    4 x <- b + y
```
Upon choosing a query, the corresponding Stack Overflow page will open in your browser.