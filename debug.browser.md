## Description
This function brings up an interactive debugger that works similarly to the R browser() function. Any execution of a script can be explored by stepping through the code line-by-line an infinite number of times. 

***Note** this function takes no parameters and has no return value.

## Table of Contents
### [Initializing and Quitting](#init)
### [Help](#help)
### [Moving Forward](#mvf)
### [Moving Backward](#mvb)
### [Locating Yourself and Jumping Anywhere](#ltp)
### [Getting the Simulated Execution Environment](#mve)

## Usage

All of the examples in the Usage section are based on the following script named "testScript.R"
```{r}
x <- 1
foo <- "bar"
a <- x + 2
bar <- "foo"
z <- a * 7
```

### Initializing and Quitting <a name="init"></a>

To initialize, run `debug.init("testScript.R")`.

After, calling `debug.browser()` will produce the following,
```{r}
Debugger initialized, type "help" for more information or Q to quit
testScript.R
1: x <- 1
Debug>
```
`Debug>` is a prompt, similar to the normal `>` console prompt or the `Browser[1]>` prompt when debugging.

Entering `Q` will quit the browser.
```{r}
Debug> Q
[1] "Quitting"
>
```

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
After [initialization](#init), to move forward, the n commands bring you forward in execution. 
Given the following state of execution,
```{r}
1: x <- 1
Debug>
```
entering `n` will move the execution forward by one line*.
```{r}
1: x <- 1
Debug> n
2: foo <- "bar"
Debug> 
```
Given the original state of execution, n with integer `x` appended will jump forward `x` number of lines*. 

```{r}
1: x <- 1
Debug> n3
4: bar <- "foo"
Debug> 
```
***Note** The line that is jumped to will be the number of lines *with code*. If there is no code on line 2, but there is on line 3, and execution is at line 1, typing n will take execution to line 3. 

Given any state of execution, typing `c` will bring the execution to the end.
```{r}
Debug> c
5: z <- a * 7
Debug>
```

### Moving Backward <a name="mvb"></a>
After [initialization](#init), to move backward, the b commands bring you backward in execution. 
Given the following state of execution,
```{r}
4: bar <- "foo"
Debug> 
```
entering `b` will move the execution forward by one line*.
```{r}
4: bar <- "foo"
Debug> b
3: a <- x + 2
Debug> 
```
Given the original state of execution, b with integer `x` appended will jump backward `x` number of lines*. 

```{r}
4: bar <- "foo"
Debug> b2
2: foo <- "bar"
Debug>
```
***Note** The line that is jumped to will be the number of lines *with code*. If there is no code on line 3, but there is on line 2, and execution is at line 4, typing b will take execution to line 2. 

### Locating Yourself and Jumping Anywhere <a name="ltp"></a>

After [initialization](#init), to find which line of execution you are currently at, enter `l`
```{r}
Debug> l
3: a <- x + 2
Debug>
```
To jump to a specified line, enter `lx` where x is an integer corresponding to a line number*.

```{r}
Debug> l1
1: x <- 1
Debug> l5
5: z <- a * 7
Debug> l2
2: foo <- "bar"
Debug> 
```

***Note** This will jump to lines with code. If a line is specified that does not have code, the line closest that occurs before the specified line will be chosen. Example, specifying `l8` here will jump to line 5. If line 5 and 4 had no code, line 6 had code, and line 5 was chosen, execution will jump to *line 3*. 

### Getting the Simulated Execution Environment <a name="mve"></a>
After [initialization](#init), to find which variables are present at any point in execution enter `ls`*.
```{r}
3: a <- x + 2
Debug> ls
[1] "x"   "foo"
Debug>
```
***Note** This works like a regular debugger, meaning the assumption is the current line *has not been executed*. This is why `a` does not appear in the example above. 

Entering the name of one of the current variables will return its value.
```{r}
Debug> ls
[1] "x"   "foo"
Debug> x
[1] 1
Debug> foo
[1] "bar"
Debug>
```

To actually be able to use the variables and their values in your current environment, enter `mv` to move the simulated environment to your current environment. 

Pre-Move Environment:

<img src="https://github.com/ProvTools/provDebugR/wiki/images/env1.png" width="35%" height="35%" />

```{r}
Debug> ls
[1] "x"   "foo"
Debug> mv
```
Post-Move Environment:

<img src="https://github.com/ProvTools/provDebugR/wiki/images/env2.png" width="35%" height="35%" />



 
