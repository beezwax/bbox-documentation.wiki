**`bBox Schema Notifications [ type; pathOrURL; Script Name; Credentials ]`**

```
Parameters:
  Type: "DuckDB", "OData", or "Syslog"
  PathOrURL
    DuckDB: the POSIX file path for the DuckDB database file, or "" for in memory
    OData: URL for the FileMaker Server
    Syslog: parameter not used
  Script Name: for OData only, the name of the script
  Credentials: for OData only, the OData account name & password

Result:
  text result of the SQL expression, or "?" if there was an error

Error:
  bBox_LastError ("utility")
```

***

First appeared in: 1.05

Examples in demo file: 1 example DuckDB query, 4 FileMaker scripts

Compatibility: WPE, WebDirect, Ubuntu, Server, macOS

***

This script enables or disables schema change notifications on a FileMaker Server. These events have a JSON payload that indicates what area was changed. Often a single change by a developer will trigger multiple events.

There is no equivalent function for this script step.

## Syslog Notifications

The Syslog notification type is the default method and the easiest to configure, with the last three parameters of the script step being ignored. It will probably require more work to parse the results however. You’d likely either be using the `log` (macOS) or `journalctl` (Ubuntu) commands to query syslog for messages later.

Here is an example of tailing any bBox related messages (including the schema notifications) on macOS:

`log stream --predicate "sender == 'bBox'"`

Queries with the log command can be quite complex. Just for starters, here we’ll instead get any messages from a 5 minute time period on December 11, 2024:

`log show --predicate "sender == 'bBox'" --start "2024-12-11 10:20:00" --end "2024-12-11 10:25:00"`

For Ubuntu, journalctl has some similar functionality as the macOS log command. A simple version of its usage looks like this:

`sudo journalctl -f -t bBox`


## DuckDB Notifications

DuckDB is similar to SQLite (which bBox supported in the past). For this usage, bBox can use DuckDB to quickly hand off messages for later consumption.

When this method is enabled you'll first need to give it a file path to create the DuckDB database file. The file path can even be just "", in which cases it will be an in-memory database.

As part of that initialization bBox will run the following SQL to set up the table for you:

`CREATE TABLE IF NOT EXISTS fm_schema_message (timestamp DATETIME DEFAULT CURRENT_TIMESTAMP, message TEXT);`

To retrieve the values later, you could use the bBox_DuckDB functions to pull in the data to FileMaker. However, if you first initialize the DuckDB file and the fm_schema_message table prior to the bBox Schema Notifications call, you can configure the database file to store the values as a .csv formatted data instead of the native DuckDB format. The data could then be imported into a FileMaker table, processed by a log aggregation utility, or whatever else you may want.


## OData Notifications

This notification method is the most complex to set up. Here we'll be using bBox's `bBox_FM_API_URL` function to help format the URL correctly.

```
Set Variable [ $baseURL ; Value: bBox_FM_API_URL("ODATA"; "localhost"; "bBox Plug-In Demo" ) ]
bBox Schema Notifications [ Type: OData ; PathOrURL: $baseURL ; Script Name: "store_schema_change" ; Credentials: "simon:mypasswordhere" ]
```

For the database targeted by your OData call you'll need a FileMaker script that can handle the payload when it is called. In the above example that script is named `store_schema_change`. The script shouldn't be too complex, since several of OData requests could be made in quick succession.

Here's an example of what the handler might look like:
```
# store_schema_message in file bBox Plug-in Demo (fm212.beezwax.net)

#  PURPOSE
#    Called as handler for schema change events
# 
#  MODIFICATIONS
#    2024-02-02 simon_b: created
# 
#  INPUT
#    JSON indicating changes made
# 
#  OUTPUT
#    none
# 
#  NOTES
#    None
# 
Go to Layout [ “SCRATCH” (SCRATCH) ; Animation: None ]
# 
New Record/Request
Set Field [ SCRATCH::text_1 ; Base64Decode ( Get (ScriptParameter) ) // message is encoded ]
Commit Records/Requests [ With dialog: Off ]
```

### Notification Output

Here's an example of what happens when a modified script is saved:

```
{
  "account" : "simon",
  "catalog" : "script",
  "file" : "bBox Plug-in Demo.fmp12",
  "id" : "165",
  "user" : "Simon Brown"
}
```
```
{
  "account" : "simon",
  "catalog" : "script",
  "file" : "bBox Plug-in Demo.fmp12",
  "id" : "<meta>",
  "user" : "Simon Brown"
}
```

