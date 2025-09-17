## Errors

Nearly all functions may return some sort of error result. For a few functions, different types of errors can be returned in different ways.

Although avoided, it’s possible a function might return “?” as its result, as this is the default for FileMaker when the function has a serious error, or the plug-in is missing.

Most functions return their errors with the `bBox_LastError` function. It accepts a reference number, which is either a value returned from a previous function call (e.g., the value returned by `bBox_SQLiteOpen`), or a fixed value (e.g., `-1` or `"POSIX"` for shell or POSIX functions).

For shell related functions (`bBox_Shell`, `bBox_Bash`, `bBox_Zsh`) the mode flags used may affect error output. For instance, a mode flag of `32` will mean that output sent to stderr, which is normally ignored, will be included in the output of the bBox function. This can be a problem with production code, but will be useful when debugging.

The table below lists the parameter that should be used with bBox_LastError (if applicable):

| function               |  #  | text           | note                                              |
|------------------------|-----|----------------|---------------------------------------------------|
| bBox_Applescript       |  -2 | "applescript"  |                                                   |
| bBox_Bash              |  -1 | "posix".       |                                                   |
| bBox_Curl              |  -7 | "curl"         |                                                   |
| bBox_DuckDB*           |  >0 | N/A            | use reference # returned by `bBox_DuckDBOpen`     |
| bBox_ExecuteSQL        |  -2 | "SQL"          |                                                   |
| bBob_Javascript        |  -5 | "js"           |                                                   |
| bBox_EvaluateList      | N/A | N/A            | will return "?" as result                         |
| bBox_File*             |  -1 | "posix"        |                                             |
| bBox_GetCharacterStyle |  -8 | "util"         |                                                   |
| bBox_GraphicsMagick    |  -1 | "posix"        |                                             |
| bBox_Grep              |  -1 | "posix"        |                                                   |
| bBob_JavascriptNode    |  -5 | "js"           |                                                   |
| bBox_JQ                |  -1 | "posix".       |                                                   |
| bBox_MacCalendar*      |  -9 | "maccal"       |                                                   |
| bBox_MacNotification   | N/A | N/A            | will return "?" as result                         |
| bBox_Pasteboard*       |  -8 | "util"         |                                                   |
| bBox_PerformKeystrokes | N/A | N/A            |                                                   |
| bBox_PythonCompile     |  -3 | N/A            | use ref # from `bBox_PythonCompile`               |
| bBox_PythonExecute     |     |                | (future versions will use a value >0)             |
| bBox_PythonEval        |  -3 |                |                                                   |
| bBox_Python3Run        |  -3 | N/A            |                                                   |
| bBox_Ruby              |  -5 | "posix"        |                                                   |
| bBox_ReferenceInfo     | N/A | N/A            |                                                   |
| bBox_SessionInfo       |  -8 | "util"         |                                                   |
| bBox Schema Notifications|  -8 | "util"         |                                                   |
| bBox_Shell             |  -1 | "posix"        |                                                   |
| bBox_Sysctl            |  -1 | "posix"        |                                                   |
| bBox_ThreadInfo        | N/A | N/A            |                                                   |
| bBox_URLHandler        | N/A | N/A            | "?" on error                                      |
| bBox_WebView*          | N/A | N/A            | "?" on error                                      |
| bBox_XPath             |  -4 | "xpath"        |                                                   |

As an example, you would use this to check for an error from your shell script or command:

`bBox_LastError ("POSIX")`

But this to check for a DuckDB error:

`bBbox_LastError ($ref) // where $ref was reference # returned by bBox_DuckDBOpen`

## Trouble-shooting

### Loading Issues

The most likely cause of problems with FileMaker Pro or FileMaker Server not loading the bBox plug-in are missing dependencies.

The following commands can tell us if any direct dependencies are missing:

**macOS**:  `otool -L '/Library/FileMaker Server/Database Server/Extensions/bBox.fmplugin'`

**Linux**:  `ldd '/opt/FileMaker/FileMaker Server/Database Server/Extensions/bBox.fmx`

For `ldd`, look for any lines that say "lib not found".

Additionally, newer versions of FileMaker Server have gotten much better at logging why plug-ins are not loading in its Event log.

### Checking Versions

**FileMaker**: use the [bBox_Version](https://www.beezwax.net/bbox-version) function

**FileMaker**: use the [Get (InstalledPlugins)](https://help.claris.com/en/pro-help/content/get-installedfmplugins.html) function

Linux: readelf -d "/opt/FileMaker/FileMaker Server/Database Server/Extensions/bBox.fmx" | grep SONAME | grep -o "\[.*\]"

**macOS**: Check bBox version with Terminal (edit to use the correct FMP version):

` /usr/libexec/PlistBuddy -c "Print CFBundleShortVersionString" ~/Library/Application\ Support/FileMaker/FileMaker\ Pro/22.0/Extensions/bBox.fmplugin/Contents/Info.plist`

**macOS**: Check what the minimum OS supported OS version for bBox (edit to use the correct FMP version):

`otool -l ~/Library/Application\ Support/FileMaker/FileMaker\ Pro/22.0/Extensions/bBox.fmplugin/Contents/MacOS/bBox | grep minos`

## Related

* [bBox_LastError](https://www.beezwax.net/bbox-lasterror)
