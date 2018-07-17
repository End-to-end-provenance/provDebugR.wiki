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