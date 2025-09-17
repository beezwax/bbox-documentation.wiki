**For bBox Version 1.06**

***

## Script Step List

These work much like their function based counterparts, and often call the exact same code internally. However, some simplification may be required for them to work as script steps, so for more complex scenarios also check for an equivalent function.

For much of this documentation, information on functions and script steps will be interchangeable.

* bBox Applescript
* bBox Bash
* bBox Curl (version 0.98+)
* bBox DuckDB Run
* bBox Perform Script
* bBox Execute SQL
* bBox File Read
* bBox File Status
* bBox File Symlink
* bBox File Write
* bBox Get Character Style
* bBox GraphicsMagick (version 0.98+)
* bBox Grep
* bBox File Symlink
* bBox File Write
* bBox JavaScript
* bBox JQ
* bBox Mac Notification
* bBox Pasteboard Flavors
* bBox Pasteboard Get
* bBox Pasteboard Set
* bBox Perform Keystroke
* bBox Perform Script
* bBox Python3 Run
* bBox Schema Notifications
* bBox Sips
* bBox Select Menu Item
* bBox Syslog
* bBox Syslog Close
* bBox Syslog Open
* bBox Text Window Action
* bBox Text Window Open
* bBox Version
* bBox WebView Evaluate JS
* bBox WebView Load HTML
* bBox Zsh

***

## Function List

[bBox_Applescript (mode; script {; handler; param1; param2} )](https://www.beezwax.net/bbox-applescript)

[bBox_Bash ( mode; text {; param1; …; param5} )](http://www.beezwax.net/bbox-bash)

[bBox_Curl ( param1 {; param2; …; param5} )](http://www.beezwax.net/bbox-curl)

[bBox_CurrentTime ( {format} ) ](https://www.beezwax.net/bbox-currenttime)

[bBox_DoScript (filename; scriptname ( {parameter} )](https://www.beezwax.net/bbox-doscript)

[bBox_DuckDBClose ( reference )](https://www.beezwax.net/bbox-duckdbclose)

[bBox_DuckDBExec ( reference; statement; {parameters…} )](https://www.beezwax.net/bbox-sqliteexec)

[bBox_DuckDBOpen ( path; {; options} )](https://www.beezwax.net/bbox-sqliteopen)

[bBox_EvaluateList (values; expression {; delimiter} )](https://www.beezwax.net/bbox-evaluatelist)

[bBox_ExecuteSQL (filename; sqlQuery {; columnSeparator; rowSeparator; arguments…} )](https://www.beezwax.net/bbox-executesql)

[bBox_FileRead ( path; type {; offset; filename} )](https://www.beezwax.net/bbox-fileread)

[bBox_FileStatus (path {; parameter} )](https://www.beezwax.net/bbox-filestatus)

[bBox_FileSymLink (sourcePath; destinationPath {; useHardLink} )](https://www.beezwax.net/bbox-filesymlink) 

[bBox_FileWrite (data; path {; append} )](https://www.beezwax.net/bbox-filewrite)

[bBox_FM_API_URL ](https://www.beezwax.net/bbox-FM-API-URL)

[bBox_GetCharacterStyle ( text; position )](https://www.beezwax.net/bbox-getcharacterstyle)

[bBox_GraphicsMagick( mode; param1; param2 {; param3; …} )](https://www.beezwax.net/bbox-graphicsmagick)

[bBox_Grep ( mode; text; param1 {; param2; param3}; )](https://www.beezwax.net/bbox-grep)

[bBox_JavaScript ( expression {; delimiter; …}; )](https://www.beezwax.net/bbox-javascript) 

[bBox_JavaScriptNode ( mode; text; script {; param1; …}; )](https://www.beezwax.net/bbox-javascriptnode) 

[bBox_JQ ( mode; text; param1 {; …} )](https://www.beezwax.net/bbox-jq)

[bBox_LastError ( reference )](https://www.beezwax.net/bbox-lasterror) 

[bBox_MacCalendar( operation {; parameter1; parameter2} )](https://www.beezwax.net/bbox-maccalendar)

[bBox_MimeTypeForPath( path )](https://www.beezwax.net/bbox-mimetypeforpath)

[bBox_PasteboardFlavors ( {item} )](https://www.beezwax.net/bbox-pasteboardflavors)

[bBox_PasteboardGet ( mode; item; flavor )](https://www.beezwax.net/bbox-pasteboardget)

[bBox_PasteboardSet ( mode; flavor )](https://www.beezwax.net/bbox-pasteboardset)

[bBox_PerformKeystrokes ( text {; …} )](https://www.beezwax.net/bbox-performkeystrokes)

[bBox_Python3Run( mode; script {; text; param1; ...} )](https://www.beezwax.net/bbox-python3run)

[bBox_PythonCompile ( mode; script )](https://www.beezwax.net/bbox-pythoncompile)

[bBox_PythonEval( reference; expression )](https://www.beezwax.net/bbox-pythoneval)

[bBox_PythonExecute ( mode )](https://www.beezwax.net/bbox-pythonexecute)

[bBox_PythonFinalize](https://www.beezwax.net/bbox-pythonfinalize)

[bBox_PythonGetVar ( name )](https://www.beezwax.net/bbox-pythongetvar) 

[bBox_PythonSetVar ( name; value {; type} )](https://beezwax.net/bbox-pythonsetvar)

[bBox_ReferenceInfo( reference )](https://www.beezwax.net/bbox-referenceinfo)

[bBox_Ruby( mode; text; param1 {; param2; …; param5} )](https://beezwax.net/bbox-ruby)

[bBox Schema Notifications [ type; pathOrURL; Script Name; Credentials ]](https://github.com/beezwax/bbox-documentation/wiki/bBox-Schema-Notifications)

[bBox_Scp( param1; param2 {; ...} )](https://www.beezwax.net/bbox-scp)

[bBox_SessionInfo](https://www.beezwax.net/bbox-sessioninfo)

[bBox_SetEnvironmentVariable( name; value )](https://www.beezwax.net/bbox-setenvironmentvariable)

[bBox_Shell (mode; script)](https://www.beezwax.net/bbox-shell)

[bBox_Sips (mode; param1{; param2; …} )](https://www.beezwax.net/bbox-sips)

[bBox_Sort (mode; input, param1 {; param2; param3} )](https://www.beezwax.net/bbox-sort)

[bBox_SplitText( text; position; length; skipRepeats; seperator1; seperator2; delimitor )](https://www.beezwax.net/bbox-splittext) 

[bBox_SQLiteClose ( reference )](https://www.beezwax.net/bbox-sqliteclose)

[bBox_SQLiteExec ( reference; statement; {parameters…} )](https://www.beezwax.net/bbox-sqliteexec)

[bBox_SQLiteOpen ( path; {; options} )](https://www.beezwax.net/bbox-sqliteopen) 

[bBox_SQLiteOptions ( reference; columnSeparator; rowSeparator )](https://www.beezwax.net/bbox-sqliteoptions)

[bBox_StackBacktrace](https://www.beezwax.net/bbox-stackbacktrace)

[bBox_SysCtl ( {mib} )](https://www.beezwax.net/bbox-sysctl)

[bBox Syslog ( path; {; options} )](https://www.beezwax.net/bbox-syslog)

[bBox_ThreadInfo](https://www.beezwax.net/bbox-threadinfo)

[bBox_URLHandlerInfo ( scheme )](https://www.beezwax.net/bbox-urlhandlerinfo)

[bBox_Version ( { versionFormat } )](https://www.beezwax.net/bbox-version)

[bBox_WebViewEstimatedProgress( window; webviewer )](https://www.beezwax.net/bbox-webviewestimatedprogress)

[bBox_WebViewEvaluateJavaScript( window; webviewer; script {; handlerFileName; handlerScriptName} )](https://www.beezwax.net/bbox-webviewevaluatejavascript)

[bBox_WebViewIsLoading( window; webviewer )](https://www.beezwax.net/bbox-webviewisloading)

[bBox_WebViewLoadFile( window; webviewer; path )](https://www.beezwax.net/bbox-webviewloadfile)

[bBox_WebViewLoadHTML( window; webviewer; HTML {; baseurl} )](https://www.beezwax.net/bbox-webviewloadhtml)

[bBox_WebViewTitle( window; webviewer )](https://www.beezwax.net/bbox-webviewtitle)

[bBox_XPathEvaluate( expression {; delimiter} )](https://www.beezwax.net/bbox-xpathevaluate)

[bBox_XPathFinalize](https://www.beezwax.net/bbox-xpathfinalize)

[bBox_XPathInitializeFromText( mode; text {; options; namespaceValues} )](https://www.beezwax.net/bbox-xpathinitializefromtext)

[bBox_Zsh( mode; text {; …} )](https://www.beezwax.net/bbox-zsh)

***

## JavaScript Functions

 While still using JavaScript, the fm class gives access to data in FileMaker within your JavaScript script. These are only available with the `bBox Javascript` script step or the `bBox_JavaScript` function.

### fm.evaluate (expression)

Evaluate a FileMaker expression, returning any results as a JavaScript string. Since FileMaker globals can be set with this (eg., `$$myGlobalName = "text"`), it can be used both to set and get values from FileMaker.


### fm.executesql (expression)

This JavaScript method calls back to the FileMaker DB engine and a newline and tab-delimited list of results (future versions will use an array). The SQL expression is evaluated by the FileMaker database engine, and the results are returned as a Python list object.

### fm.run (filename, scriptname, {parameter})

Runs a FileMaker script with given script & file name. An optional parameter may be passed in.

To get the script’s result, use:

`fm.evaluate ("Get (ScriptResult)")`


## Python Functions

 These functions give Python scripts access to data in FileMaker.

### fm.evaluate (expression)

Evaluate a FileMaker expression, returning any results as a Python object. Since FileMaker globals can be set with this (eg., `$$myGlobalName = "text"` ), it can be used both to set and get values from FileMaker.

### fm.executesql (expression, values=None)

This Python function calls back to the FileMaker engine to evaluate your SQL expression, and returns a Python list object with the results.

For example, we can execute this in Python:

`r = fm.executesql ("SELECT id,name FROM EXAMPLE")`

and get back a result like this:

`((95.0, u'last went to sleep'), (90.0, u'calendar for year'))`

The optional values parameter is a list of one or values that will be used as SQL parameters. Here we’ll create a new record in the SCRATCH table with the values from the Python variables id and filename:

`fm.executesql ('INSERT INTO "SCRATCH" (text_1, text_2) VALUES (?,?)', [id, filename])`

### fm.run (filename, scriptname, {parameter})

Runs a FileMaker script with given script & file name. An optional parameter may be passed in.

To get the script’s result, use:

`fm.evaluate ("Get (ScriptResult)")`


## Appendix

### Usage with PSoS (Perform Script on Server) and Server Schedules

Although many functions are compatible when run server-side, there are certain limitations to be aware of.

First, any functions interacting with windows or applications are problematic. Even if a user was logged in on the server, that session is largely inaccessible to any scripts running via FMS . This, for instance, rules out quite a bit of AppleScript functionality, since you have no way of launching an application or communicating with one that has already started.

Additionally, the FMS script engine is more conservative about its environment, and it is possible to hit limits imposed by this. For instance, the sample file includes a Python based prime number generator that uses the itertools module. For each iteration created, some data is pushed onto the stack for the process. If the upper range in the example is raised above 55,000 you are likely to hit a limit on the stack size, causing the FMS script engine to crash.

Another limitation to watch for is how much data can be used in your PSoS parameters returned as a result. FileMaker 14 limits this to 1,000,000 characters. Attempts to return more then this will cause the client to hang.

### Usage within Calculation Fields

For some functions (Shell, Bash, Python, Ruby), functions will not work as expected if used in a stored calculation field. Use unstored calculations instead.
