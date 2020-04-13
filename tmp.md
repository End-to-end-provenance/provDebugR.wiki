For each line number queried, `debug.line` returns a data frame of the data 
that the procedure in that line inputs and outputs.

Each data frame contains the following columns:
* name: The name of the data.
* value: The value of the data.
* container: The type of the container of the data.
* dimension: The size of the container.
* type: The data type(s) contained within the container.

## Usage

The function signature for `debug.line` is:
```
debug.line(..., script.num = 1, all = FALSE)
```

This function may be called after initialising the debugger using either 
`prov.debug`, `prov.debug.run`, or `prov.debug.file`. For example:
```
prov.debug.run("myScript.R")
debug.line(5)
debug.line(all = TRUE)
debug.line(5, 10, script.num = 2)
```

## Output Examples
Let `myScript.R` be the following:
```
x <- 1:3
y <- c("a", "b", "c")
xy <- data.frame(x, y, stringsAsFactors = FALSE)
print(xy)
```

### 1. The line has both inputs and output data nodes
The result for `debug.line(3)` is:
```
Results for:
  startLine scriptNum                                             code
1         3         1 xy <- data.frame(x, y, stringsAsFactors = FALSE)

$`1`
$`1`$input
  name       value container dimension      type
1    x       1 2 3    vector         3   integer
2    y "a" "b" "c"    vector         3 character

$`1`$output
  name     value  container dimension               type
1   xy Row 1 1 a data_frame       3,2 integer, character
```
Variables `x` and `y` are listed in the 'input' table as they are used in the procedure.

Variable `xy` is listed in the 'output' as the result from the 
procedure is assigned to that variable.

