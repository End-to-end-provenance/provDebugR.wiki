### Description
Debug variable type can be used to examine how a variable's type changes throughout the execution of a script.

This function takes variable names as parameters. It returns each instance where those variables were assigned new values, what the value is, and the value's type. Alternatively, pass the variable name and receive back whether or not the variable's type changed throughout execution.

```{r}
debug.variable.type(..., just.logical = F)
```
***
### Parameters
`...` Variable(s) the type of which to examine. Can be single elements or vectors/lists.

`just.logical` If TRUE, returns whether the variable type has changed. If FALSE, returns the actual values throughout execution. Default is FALSE.

### Return Value
If no parameters were passed to the function, a vector of possible variables will be returned. If variables were passed to the function, a list of data frames is returned. Each data frame corresponds to one of the variables, and includes information about the script, line, scope, and type. 
***
### Usage

A sample script:
```{r}
a <- 4
j <- "hello world"
c <- 3 + a
test <- data.frame(a, j, c)
a <- as.character(c)
```

Calling `debug.variable.type()` with no parameters will return a vector of possible variables to examine. For the sample script above, the following would be returned:
```{r}
Possible results:
[1] "a"    "j"    "c"    "test"
```

Calling the function on a single variable, `debug.variable.type("a")`, or multiple variables, `debug.variable.type("a", "test"), will return a list of data frames.
```{r}
$a
  script line       scope      type
1      0    1 R_GlobalEnv   numeric
2      0    5 R_GlobalEnv character

$test
  script line       scope                             type
1      0    4 R_GlobalEnv data_frame, with dimensions: 1,3
```

In order to examine whether a variable has changed, set `just.logical = TRUE`. For example, `debug.from.variable("a", "test", just.logical = TRUE)` will return the following: 
```{r}
$a
[1] TRUE

$test
[1] FALSE
```