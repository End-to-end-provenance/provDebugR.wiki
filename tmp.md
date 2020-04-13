For each line number queried, `debug.line` returns a data frame of the data 
that the procedure in that line inputs and outputs.

Each data frame contains the following columns:
* name: The name of the data.
* value: The value of the data.
* container: The type of the container of the data.
* dimension: The size of the container.
* type: The data type(s) contained within the container.

## Usage

`debug.line` may be called after initialising the debugger using either 
`prov.debug`, `prov.debug.run`, or `prov.debug.file`.

## Examples
