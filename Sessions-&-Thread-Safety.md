## General Issues

Let's define our terms like so:

**thread safe**: if multiple PSOS (Perform Script on Server) or server script schedules can use the same function/script step AND multiple unrelated calls can occur in that session. The bBox_Bash function is an example of this, since each call is atomic and has no side effects. Of course, if you make two seperate calls to a shell script that writes its results to a file at the same path, your script will of created its own conflicts.

**session safe**: some functions need each PSOS or script schedule session to maintain its own context for those functions, so simultaneous calls may be made safely from two different sessions, but it is not safe to attempt more than one at a time.

## Python

The `bBox_PythonExecute` and `bBox_PythonEval` functions only support having a single instance of the Python VM at any one time. This is mainly due to complications with Python's GIL (Global Interpereter Lock). Recent changes to Python may allow the removal of this limitation in the future however.

If you’ll potentially have overlapping calls, you should implement a blocking mechanism (mutex) so that only one call can running. For simpler usage, the `bBox_Python3Run` function may be an alternative, since it is thread safe, but does not support using functions from bBox's `fm` class.

## Usage by Function

Below is a list of some exceptions to be aware of:

`bBox_LastError`: result is session safe for most cases; for DuckDB it is also thread safe

`bBox_JavaScript`: session and thread safe, but `bBox_LastError("JS")` is only session safe

`bBox_JavaScriptNode`: session & thread safe

`bBox_PythonExecute` & `bBox_PythonEval`: these functions are not thread or session safe

`bBox_Python3Run`: thread safe

`bBox_DuckDB*`: DuckDB functions are session and thread-safe

`bBox_XPath`: session safe

## FMS Script Engine Considerations

If using more than one script engine process there may be some additional considerations. For instance, is it possible that one script session may still have a file open for writing when a second script attempts to modify the file somehow?