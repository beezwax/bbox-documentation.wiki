**`bBox Schema Notifications [ type; pathOrURL; Script Name; Credentials ]`**

* Parameters:
  * type: "DuckDB", "OData", or "Syslog"
  * pathOrURL
    * DuckDB: the POSIX file path for the DuckDB database file, or "" for in memory
    * OData: URL for the FileMaker Server
    * Syslog: parameter not used
   * Script Name: for OData only, the name of the script
   * Credentials: for OData only, the OData account name & password

* Result:
  * text result of the SQL expression, or "?" if there was an error

* Error:
  * bBox_LastError ("sql")

***

First appeared in: 1.4

Examples in demo file: 2 (FM scripts only)

Compatibility:   WPE, WebDirect, Ubuntu, Server, macOS

––––––––––

