**`bBox_PythonCompile( mode; script )`**
```
Parameters:
   mode:
      0 = convert both input and output line endings
      1 = skip conversion of carriage returns (the FileMaker end-of-line marker) to new lines
      8 = keep any previous globals
      9 = skip conversion, keep previous globals
   script: text to be compiled and executed later

Result:
   session reference

Error:
   bBox_LastError ($reference)

Script Step:
   none
```
***

First appeared in: 0.50

Examples in demo file: 30

Compatibility:   Client, macOS, Server, Ubuntu, WebDirect, WPE

***

Initializes the Python environment and compiles the script into byte code.

Once compiled, execute the script using one or more calls to bBox_PythonExecute.

When no longer needed, purge environment by calling `bBox_PythonFinalize`.

By default, if there is a previously created Python environment that has not been Finalized, it will still be released, but an error may be set. To have the environment persist, add in 8 to the mode flags. This may be useful if you, for example, wanted to have the global variables from the last execution be retained.

When running PSOS or as a script schedule, always check if another PSOS session is still running & interacting with Python. This is because the FileMaker script engine can only have one copy of the Python environment at a time. You can also use the `bBox_Python3Run` function, which is able to spawn multiple (and separate) Python instances.

Be sure to check the current installation requirements before attempting to use.

There are over 30 examples of Python scripts in the bBox Plug-in Demo file. In addition to those, also see the bzPython module at https://beezwax.net/bzmodules/bzpython-fm for additional examples of FileMaker-Python integration.


