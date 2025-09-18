**`bBox_PerformKeystrokes( text {; ...} )`**
```
Parameters:
   text: one or more text parameters with characters to key in

Result:
   none

Error:
   none

Script Step:
   none
```
***

First appeared in: 0.80

Examples in demo file: 1

Compatibility:   Client, macOS

––––––––––

Key in the text parameters as if typed by user. This includes escape codes to enter modifiers such as Command and Shift key.   

To use a command key combination, the first character in the parameter must be an “@” (at symbol). After that, one or more key modifiers are then used. These are:

`^` – Control

`_` – Option

`$` – Shift

`~` – 0.5 second pause




