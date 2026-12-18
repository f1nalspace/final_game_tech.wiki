### Table of Contents

- [Using the default shell](#section_category_process_shell_default)
- [Using a specific interpreter](#section_category_process_shell_custom)

A script is not an executable, it needs an interpreter. [fplProcessContext::shellMode](fplProcessContext-Struct-Reference#adf1c1ece77485ec4ae8b7eb9b423fc09) lets FPL put one in front, so a script or a whole command line can be started the same way a program is.

# <a name="section_category_process_shell_default"></a> Using the default shell

[fplProcessShellMode_Default](Process-functions#gga73f23ec83256ffc38bfb8782237dc7ddabf23ecddbb80cc09c5fd0f984da540fb) runs the command line through the shell of the platform - the command processor from the ComSpec environment variable (usually cmd.exe) on Windows and /bin/sh on POSIX.

```c
 context = ;
context. = "\"/home/me/scripts/backup.sh\" --full";
context. = ;
context. = ;
context. = ;
```

A shell mode composes exactly **one** command line out of the context:

- [fplProcessContext::name](fplProcessContext-Struct-Reference#a5fe625267c7c98ae22f3040221e5b6c5) is taken over unchanged, so it may use shell syntax - a pipe, a redirection or a chain of commands - or be the source code of an interpreter.
- [fplProcessContext::argumentLine](fplProcessContext-Struct-Reference#aa57dff2b7e5d7ed4927f08036a9a3bd5) is taken over unchanged as well.
- The entries of [fplProcessContext::arguments](fplProcessContext-Struct-Reference#aa38d42075341a5c39374f3f4fad75a3d) are quoted, because those are data and have to arrive at the program unchanged.

> **Note:** Because the name is taken over unchanged, a program path that contains spaces has to be quoted by the caller - exactly like it would have to be on a command line.

The exit code of the result is the exit code of the shell, and every shell hands the exit code of the command through.

# <a name="section_category_process_shell_custom"></a> Using a specific interpreter

[fplProcessShellMode_Custom](Process-functions#gga73f23ec83256ffc38bfb8782237dc7ddaf8aa9a41089b6fdf76c379b86885895d) starts the interpreter from [fplProcessContext::shellPath](fplProcessContext-Struct-Reference#a72c5e573672c8745c5b59472bbddbadf) instead. That can be another shell (bash instead of sh, PowerShell instead of cmd.exe) or a language interpreter.

[fplProcessContext::shellArgument](fplProcessContext-Struct-Reference#aa37ac9ddb3b42638818226901ed4c679) is the argument that tells it to execute the command line. Without it FPL uses "-c" on POSIX and "/c" on Windows.

```c
 context = ;
context. = "print('hello from python')";
context. = ;
context. = "/usr/bin/python3";
context. = "-c";
context. = ;
context. = ;
```

> **Note:** [fplProcessShellMode_Custom](Process-functions#gga73f23ec83256ffc38bfb8782237dc7ddaf8aa9a41089b6fdf76c379b86885895d)
> without a
> 
> [fplProcessContext::shellPath](fplProcessContext-Struct-Reference#a72c5e573672c8745c5b59472bbddbadf)
> is rejected as
> 
> [fplProcessResultType_InvalidArguments](Process-functions#gga05e5eee86724cb3ab6f3a80988291e74a0815d1c9e4ec5964b83ab9f2bd2067a3)
> .

The default shell of Windows is started with "/s /c", because only with the /s does cmd.exe remove exactly the outer pair of quotes and leave everything else alone.

A POSIX shell only executes a script file that is marked as executable. A shell mode does not change that.
