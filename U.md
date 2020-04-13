## Initialisation

provDebugR must be initialised using one of the following functions before the rest
of its suite of functions becomes available.
* prov.debug.run
* prov.debug
* prov.debug.file

### `prov.debug.run(script)`
`prov.debug.run` takes in the path to an R or Rmd script and executes the script 
using [rdtLite](https://cran.r-project.org/web/packages/rdtLite/index.html) to 
collect provenance before initialising the debugger.
```
library(provDebugR)
prov.debug.run("myScript.R")
```

### `prov.debug()`
Alternatively, if 
[rdtLite](https://cran.r-project.org/web/packages/rdtLite/index.html)'s 
`prov.run` function was just called, the provenence stored in memory can be used
directly to initialise the debugger.
```
library(rdtLite)
library(provDebugR)
prov.run("myScript.R")
prov.debug.run()
```

### `prov.debug.file`
Lastly, the debugger may also be initialised using a PROV-JSON provenance file.
```
library(rdtLite)
prov.debug.file("provJsonFileName.json")
```

