Mode parameters are used to set bit flags that change options or behaviors of bBox function calls.

Support for these flags varies with the function being used. They may also be combined together if needed.

For instance, if you were doing a bBox_Zash call, and you didn't want bBox to adjust line endings on both input, but did wanted to disown the process (so that FileMaker would not wait for a response), you would use a mode value of 1 + 4, for a total of 5:

`bBox_Zsh (5, "/usr/local/mylongrunningscript.sh")`

Below is a list of all available mode flags, but check the information for the specific function or script step before using any of these options. Typically however invalid options will be ignored.
```
  mode flags
   +1: skip conversion of carriage returns to line feeds on input
   +2: skip conversion of line feeds to carriage returns on output
   +4: run asynchronously (don't wait for output)
   +8: skip finalization (keep context)
  +16: use alternate path for command
  +32: combine stdout & stderr (to get error output that does not go to stdout)
  +64: unzip container references
 +128: ignore error results (usually used with +32)
```
Most functions will only support a subset of the available modes.

Unzipping of parameter references only available since version 0.99.7.