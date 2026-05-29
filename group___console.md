# Console functions

This category contains function for handling console in/out. [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplConsoleError](#gac16fe50a931218997790ee6f2016d1fe) (const char \*text)<br>Writes the given text to the standard error console buffer. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplConsoleFormatError](#gafb6346ec068353297b8be6dd2da20375) (const char \*format,...)<br>Writes the given formatted text to the standard error console buffer. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplConsoleFormatOut](#ga247dcad4f9344892b80ac2c020118750) (const char \*format,...)<br>Writes the given formatted text to the standard output console buffer. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplConsoleOut](#ga1497e859bae3337de01c16a0bd524c6c) (const char \*text)<br>Writes the given text to the standard output console buffer. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) char | [fplConsoleWaitForCharInput](#ga25e496f6bf37a5b80fc082825f35f2ab) (void)<br>Waits for a character to be typed in the console input and returns it. |

<a name="details"></a>
## Detailed Description

This category contains function for handling console in/out.

<a name="doc-func-members"></a>
## Function Documentation

<a name="gac16fe50a931218997790ee6f2016d1fe"></a>
## fplConsoleError()

```c
fpl_platform_api void fplConsoleError ( const char * text)
```

Writes the given text to the standard error console buffer.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | text | The text to write into the standard error console. |

> **Note:** This is most likely just a wrapper call to fprintf(stderr).

<a name="gafb6346ec068353297b8be6dd2da20375"></a>
## fplConsoleFormatError()

```c
fpl_common_api void fplConsoleFormatError ( const char * format, ... )
```

Writes the given formatted text to the standard error console buffer.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | format | The format used for writing into the standard error console. |
| \[in\] | ... | The dynamic arguments used for formatting the text. |

> **Note:** This is most likely just a wrapper call to vfprintf(stderr).

<a name="ga247dcad4f9344892b80ac2c020118750"></a>
## fplConsoleFormatOut()

```c
fpl_common_api void fplConsoleFormatOut ( const char * format, ... )
```

Writes the given formatted text to the standard output console buffer.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | format | The format used for writing into the standard output console. |
| \[in\] | ... | The dynamic arguments used for formatting the text. |

> **Note:** This is most likely just a wrapper call to vfprintf(stdout).

<a name="ga1497e859bae3337de01c16a0bd524c6c"></a>
## fplConsoleOut()

```c
fpl_platform_api void fplConsoleOut ( const char * text)
```

Writes the given text to the standard output console buffer.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | text | The text to write into the standard output console. |

> **Note:** This is most likely just a wrapper call to fprintf(stdout).

<a name="ga25e496f6bf37a5b80fc082825f35f2ab"></a>
## fplConsoleWaitForCharInput()

```c
fpl_platform_api char fplConsoleWaitForCharInput ( void )
```

Waits for a character to be typed in the console input and returns it.

> **Note:** This is most likely just a wrapper call to getchar().

> **Returns:** Returns the character typed in the console input.
