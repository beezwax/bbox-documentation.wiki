**`bBox_Zsh( mode; text {; ...} )`**

```
Parameters:
   mode:
      0 = convert both input and output line endings, wait for output
      1 = skip conversion of carriage returns (the FileMaker end-of-line marker) to new lines
      2 = skip translation of new lines in shell output to carriage returns
      4 = don't wait for completion (asynchronous)
      32 = combine output from stdout & stderr
      128 = ignore errors
   text: input text to be processed
   …: additional Zsh options or parameters (optional)

Result:
   stdout from Zsh execution (truncated to a maximum of 160 MB)

Error:
   bBox_LastError ("posix")

Script Step:
   bBox Zsh [ Script; $1; $2; $3; $4 ]
```

***

First appeared in: 0.95

Examples in demo file: 8

Compatibility: Client, macOS, Server, Ubuntu, WebDirect, WPE

***

Executes the given text using the zsh shell.

You can use zsh’s -s option to use parameters from FileMaker in your zsh script. The following FileMaker calculation can help illustrate:
```
bBox_Zsh (0; "echo $1 :: $2"; "-s"; "value 1"; Quote ("value2"))
```
The output will then be:
```
value 1 :: "value2"
```

This function supports [container field references](https://github.com/beezwax/bbox-documentation/wiki/Parameters). macOS now defaults to using Zsh, and its version of Bash is now quite a bit behind what is on Linux, so on macOS you may want to use `bBox_Zsh` instead. Zsh is also available on Ubuntu, but is not installed by default.

For macOS, Zsh is the default user shell. Zsh is largely compatible with Bash, and many scripts will run correctly with either.

On Ubuntu, Zsh is not installed by default. You can install Zsh with the command:

```
sudo apt-get install zsh
```

Scripts and their commands will be limited to 600 seconds of sustained CPU usage and 2 GB of memory. Use to get the exit status (error number) from your script.

While debugging, you may want to add 192 to your mode value (32 to combine stdout & stderr, and 128 to ignore error results). Otherwise you'll just get a function result of "?" instead of the shell's error message.
