### Table of Contents

- [Writing text](#section_category_console_out)
- [Writing formatted text](#section_category_console_formatout)
- [Reading a character](#section_category_console_input)
- [Notes](#section_category_console_notes)

FPL provides a couple of functions for writing text to the console and reading a single character from it.

These work with the standard output and standard error streams.

> **Note:** To get an actual console window on Windows, include the
> 
> [fplInitFlags_Console](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254daba969105be04aa6549994893bc6a9deb)
> flag when calling
> 
> [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)
> .

# <a name="section_category_console_out"></a> Writing text

Use [fplConsoleOut()](Console-functions#ga1497e859bae3337de01c16a0bd524c6c) to write plain text to the standard output and [fplConsoleError()](Console-functions#gac16fe50a931218997790ee6f2016d1fe) to write plain text to the standard error stream.

```c
("Hello from standard output\n");
("Something went wrong\n");
```

# <a name="section_category_console_formatout"></a> Writing formatted text

For printf-style formatting, use [fplConsoleFormatOut()](Console-functions#ga247dcad4f9344892b80ac2c020118750) for the standard output and [fplConsoleFormatError()](Console-functions#gafb6346ec068353297b8be6dd2da20375) for the standard error stream.

Both take a format string followed by a variable number of arguments.

```c
int frame = 42;
("Current frame: %d\n", frame);
("Failed to load asset '%s'\n", "player.png");
```

# <a name="section_category_console_input"></a> Reading a character

Use [fplConsoleWaitForCharInput()](Console-functions#ga25e496f6bf37a5b80fc082825f35f2ab) to block until a single character is typed into the console input, and return it.

```c
("Press any key to continue...\n");
char c = ();
("You pressed: %c\n", c);
```

# <a name="section_category_console_notes"></a> Notes

- [fplConsoleOut()](Console-functions#ga1497e859bae3337de01c16a0bd524c6c) and [fplConsoleError()](Console-functions#gac16fe50a931218997790ee6f2016d1fe) are simple wrappers around fprintf(stdout) / fprintf(stderr).
- [fplConsoleFormatOut()](Console-functions#ga247dcad4f9344892b80ac2c020118750) and [fplConsoleFormatError()](Console-functions#gafb6346ec068353297b8be6dd2da20375) are wrappers around vfprintf().
- [fplConsoleWaitForCharInput()](Console-functions#ga25e496f6bf37a5b80fc082825f35f2ab) is a wrapper around getchar().
