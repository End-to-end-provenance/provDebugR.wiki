# Welcome to the provDebugR wiki!

Welcome! This wiki is designed to help users make use of and better understand provDebugR. Commonly asked questions are answered here as well as an in-depth description of provDebugR's functionality. 

# What is provDebugR and what makes it unique?

ProvDebugR is a postmortem debugging tool that leverages provenance and is created for use on R scripts. 

A typical debugger pauses execution at pre-determined points so a user can observe the execution environment. This functionality allows them to step through the program line-by-line and watch how variables change and observe where the flow of control leads. 

ProvDebugR's use of provenance allows all of this functionality with a twist. Users can execute their scripts as they make changes. If upon execution they encounter an error, bug, or an unexpected outcome, all of the functionality of provDebugR becomes available to the user. This is accomplished through the use of *provenance*. A provenance-based debugger allows the user to be able to step through the script's last execution, forwards and backwards, as many times as they want. It also allows for tracking variables throughout the script to observe type changes and connections to other variables. Provenance is collected through the use of [RDataTracker](https://github.com/End-to-end-provenance/RDataTracker).

# Why provDebugR?

This tool was created to further incentivize the use of provenance in scientific analysis. When scientists use tools like this or RClean, they implicitly collect provenance which can be used to make data analysis more reproducible and transparent. To learn more about provenance collection from a scientific perspective, [click here](https://github.com/End-to-end-provenance/RDataTracker/wiki/Background-Literature).

# Using provDebugR

ProvDebugR relies upon the user executing their script through the debugging interface. When this happens, the suite of functions in the package become available to the user. To simplify this process, analysts with RStudio can use addins. An addin that creates a debugging button ships with the package. This button can be bound to a keyboard shortcut so running the script is as simple as hitting a keystroke. 

After the script is run the following functions can be run:

### [[debug.browser|debug.browser]]
Functions similarly to the R browser() function. Allows a past execution to be stepped through line-by-line, forward or backward, as many times as the user wants.  

### [[debug.variable.type|debug.variable.type]]
This function takes variable names as parameters. It returns each instance where those variables were assigned new values, what the value is, and the value's type. Alternatively, pass the variable name and receive back whether or not the variable's type changed throughout execution. 

### [[debug.from.type|debug.from.type]]
Given a variable name and type, returns the lines where the variable is that type.

### [[debug.from.line|debug.from.line]]
Given a line number, returns the referenced variables on that line and what their values are post-execution of that line. Alternatively, provides the state of the script's execution at that line.

### [[debug.lineage|debug.lineage]]
Given variables, provides the lineage, either forward or backward, of those variables. 

### [[debug.error.trace|debug.error.trace]]
Returns the lineage of the error a script produced (if an error exists). Can also query Stack Overflow for similar errors and provide the user the option to open one of the similar questions in the browser. 

### [[debug.warning.trace|debug.warning.trace]]
Returns the lineage of the warnings a script produced (if a warning exists).

### [[debug.gadget|debug.gadget]]
Launches a shiny gadget in RStudio. As an add-in, can also be bound to a keystroke.