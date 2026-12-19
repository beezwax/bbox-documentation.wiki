## Python & JavaScript

For these languages there is an added class that can be used to directly integrate from those languages with FileMaker. 

 query FileMaker, update tables, or run scripts. For Python, you will need to add the following to your script:

`import fm`

Except for the `fm.executesql` function, the parameters are identical for Python & JavaScript. In a future bBox version the JavaScript executesql parameters will be identical.

The functions are:

* bBox_Bash function & script step
* fm.evaluate (expression)
  * expression: text containing a valid FileMaker calculation
  * result: a Python value based on result of expression
* fm.executesql (expression) [JAVASCRIPT]
  * expression: a FileMaker SQL expression
  * result: a string result from the SQL query (or ?)
* fm.executesql (expression {, values} ) [PYTHON]
  * expression: a FileMaker SQL expression
  * values: one or more SQL parameters to be used in the SQL expression
  * result: a string result from the SQL query (or ?)
* fm.run (filename, scriptname {, parameter} )
  * filename: FileMaker file name
  * scriptname: FileMaker script name to run
  * parameter: passed to FileMaker script

The `fm.evaluate` function may seem to be mainly about pulling data out of FileMaker into Python, but you can also push data out by setting FileMaker variables with the evaluate statement. `fm.executesql` can naturally work in both directions using a SELECT statement to pull data in, or an UPDATE or INSERT to push data out to FileMaker. Rows and columns are returned as a non-mutable Python list (tuple), so there is no need to specify characters to delimit these like you would with FileMaker’s ExecuteSQL function.

## DuckDB

The bBox implementation of DuckDB also has two extensions that allow DuckDB statements to reference or set FileMaker values.

## `fmevaluate (<filemaker-expression>)`

This extension functions as a simple scalar function used to evaluate a FileMaker expression (calculation) using the current FileMaker context. Both the input and the result of the calculation use varchar data.

## `fmtable (<SQL-statement>)`

This extension executes the FileMaker SQL (sometimes called "FQL") and returns the result as a DuckDB table.
You can then query that result as part of the DuckDB statement, or create a new DuckDB table using the result.

As an example, here we'll gather some field data from the EXAMPLE table in FileMaker and use it to populate an Example table in DuckDB:
```
CREATE TABLE example AS
SELECT c0 AS name, c1 AS category, c2 AS notes
FROM fmtable('SELECT name, category, notes FROM Example');
```
