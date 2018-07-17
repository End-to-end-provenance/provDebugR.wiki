### Description
Debug from line can be used to examine the variables that exist in a script on a line-by-line basis.

Given script line numbers will return the referenced variables on that line and what their values were post-execution of that line. Alternatively, will provide the state of the script's execution at those lines.

```{r}
debug.from.line(..., state = F, script.num = 0)
```
***
### Parameters
`...` Line(s) to examine. Can be a single line, vector, list, or range of lines.

`state` If FALSE, returns the references to variables on inputed line(s). If TRUE, returns the state of all variables up to that point in execution. Default is FALSE.

`script.num` If 0, only examines variables from the main script. If 1 or higher, examines variables from further nested source scripts. Default is 0.

### Return Value
A list of one data frame per line, containing information about the variable(s) on that line, including the variable name (or code), value, container, container dimensions, type (in JSON format in case the variable has multiple types), and script. If no parameters were passed, returns a data frame containing the state of all variables at the end of execution.

***
### Usage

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

Calling `debug.from.line()` with no parameters will return the state of all variables at the end of execution. For the example script above, the following would be returned:

```{r}
[1] "State of all variables at end of execution:"
       var/code           val  container dim                                 type script
1             x  data/1-x.csv data_frame 5,2 { "type" : [ "integer", "integer" ]}      0
2             z             5     vector   1            { "type" : [ "numeric" ]}      0
3             y        a test     vector   1          { "type" : [ "character" ]}      0
4             j  data/5-j.txt     vector   3               { "type" : [ "list" ]}      0
5 warning.trace #ddg.function     vector   1          { "type" : [ "character" ]}      0
```

Calling the function on a single line, `debug.from.line(3)`, or multiple lines, `debug.from.line(1:3, 6)` will return a list of data frames, containing the variables referenced on each inputed line:

```{r}
$`1`
  var/code          val  container dim                                 type script
1        x data/1-x.csv data_frame 5,2 { "type" : [ "integer", "integer" ]}      0

$`2`
  var/code val container dim                      type script
1        y   2    vector   1 { "type" : [ "numeric" ]}      0

$`3`
  var/code val container dim                      type script
1        z   5    vector   1 { "type" : [ "numeric" ]}      0
2        y   2    vector   1 { "type" : [ "numeric" ]}      0

$`6`
       var/code           val container dim                        type script
1 warning.trace #ddg.function    vector   1 { "type" : [ "character" ]}      0
```

In order to examine the state of all variables up to a line in the script, set `state = TRUE`. For example, `debug.from.line(4, state = TRUE)` will return the following:

```{r}
$`4`
  var/code          val  container dim                                 type script
1        x data/1-x.csv data_frame 5,2 { "type" : [ "integer", "integer" ]}      0
2        z            5     vector   1            { "type" : [ "numeric" ]}      0
3        y       a test     vector   1          { "type" : [ "character" ]}      0
```