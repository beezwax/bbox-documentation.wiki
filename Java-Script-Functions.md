While still using JavaScript, the fm class gives access to data in FileMaker within your JavaScript script. These are only available with the `bBox Javascript` script step or the `bBox_JavaScript` function.

### fm.evaluate (expression)

Evaluate a FileMaker expression, returning any results as a JavaScript string. Since FileMaker globals can be set with this (eg., `$$myGlobalName = "text"`), it can be used both to set and get values from FileMaker.


### fm.executesql (expression)

This JavaScript method calls back to the FileMaker DB engine and a newline and tab-delimited list of results (future versions will use an array). The SQL expression is evaluated by the FileMaker database engine, and the results are returned as a Python list object.

### fm.run (filename, scriptname, {parameter})

Runs a FileMaker script with given script & file name. An optional parameter may be passed in.

To get the script’s result, use:

`fm.evaluate ("Get (ScriptResult)")`
