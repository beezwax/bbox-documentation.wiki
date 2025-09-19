**`bBox_DuckDBExec(reference; sqlQuery {; parameters} )`**
```
Parameters:
   reference: session ID returned by bBox_DuckDBOpen
   statement: text containing one or more DuckDB statements
   parameters: zero or more values to be used in the SQL statement(s)

Result:
   query result as text

Error:
   bBox_LastError ($reference)

Script Step:
   none
```
***

First appeared in: 1.05

Examples in demo file: 10

Compatibility:   Client, macOS, Server, Ubuntu, WebDirect, WPE

***

Execute the DuckDB statements, using zero or more SQL parameters.

At this time, container data will be converted to its GetAsText equivalent.

Your SQL may use a FileMaker calculation using the fmevaluate function. For instance:

```
SELECT fmevaluate ("List (demo_EXAMPLE__filtered::name)")
```
