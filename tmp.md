For each variable queried, `debug.variable` returns a data frame of all 
instances (data nodes) of that variable.

Each data frame contains the following columns:
* value: The value of the variable.
* container: The type of the container of the variable.
* dimension: The size of the container.
* type: The data type(s) contained within the container.
* scriptNum: The script number the variable is associated with.
* startLine: The line number the variable is associated with.

## Usage

The function signature for `debug.variable` is:
```
debug.variable(..., val.type = NA, script.num = 1, all = FALSE)
```

The paremeters of this function are:
* `...` : The variable names to be queried.
* `val.type` : 	Optional. If not NA, this filters the results to contain 
only instances where the valType (container or type) has the queried type. 
Only one type may be queried per function call.
* `script.num` : The script number of the queried variables. 
Defaults to script number 1 (main script).
* `all` : If TRUE, results for all variables of the specified script will be returned.

This function may be called only after initialising the debugger using either 
`prov.debug`, `prov.debug.run`, or `prov.debug.file`. For example:
```
prov.debug.run("test.R")
debug.variable("x")
debug.variable(all = TRUE)
debug.variable("a", "b", "x", val.type = "logical")
debug.variable("a", "b", "x", script.num = 3)

```
## Output Examples
