## Description
This function brings up an interactive debugger that works similarly to the R browser() function. Any execution of a script can be explored by stepping through the code line-by-line an infinite number of times. 

***Note** this function takes no parameters and has no return value.

## Table of Contents
### [Initializing](#init)
### [Help](#help)
### [Moving Forward](#mvf)

## Usage

All of the examples in the Usage section are based on the following script named "testScript.R"
```{r}
x <- 1
foo <- "bar"
a <- x + 2
bar <- "foo"
z <- a * 7
```

### Initializing <a name="init"></a>

Calling `debug.browser()` after `debug.init("testScript.R")` has been run, will produce the following,
```{r}
Debugger initialized, type "help" for more information or Q to quit
testScript.R
1: x <- 1
Debug>
```
`Debug>` is a prompt, similar to the normal `>` console prompt or the `Browser[1]>` prompt when debugging.

### Help <a name="help"></a>
Entering `help` will produce the following,

```{r}
Debug> help
This is a postmortem debugger for R 
 n - Move forward one line
 n* - Move forward * number of times (where * is an integer) 
 b - Move backward one line
 b* - Move backward * number of times (where * is an integer)
 c - moves to end of 'execution'
 ls - prints name of variables at the current point of 'execution'
 l - print the current line
 l* - Move to line * (where * is an integer)
 mv - moves the current debugging environment to the Global Environment
 help - brings up this dialog 
 Q - quits the debugger
```

### Moving Forward <a name="mvf"></a>
After [initialization](#init) To move forward, the n or n* commands bring you forward in execution. 

