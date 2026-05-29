# Assertion & Debug

This category contains assertion &amp; debug macro functions. [More...](#details)

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [fplAlwaysAssert](#ga63102ad9913c00f34ea320cab6f0a162)(exp)<br>Always crashes the application with a null-pointer assignment when the specified expression evaluates to false. |
| #define | [fplAssert](#ga966f7de1265d2a2114a2432f83ce7152)(exp)<br>Breaks with a runtime assertion when the specified expression evaluates to false. |
| #define | [fplAssertPtr](#gab77f42de2da51309d5d57f03b9dd6fc6)(ptr)<br>Breaks when the specified pointer is null. |
| #define | [fplDebugBreak](#gab824a68efaf8cca5331f8b8979fd3a11)()<br>Stops the debugger on this line always. |
| #define | [fplStaticAssert](#ga7f62d3b323ce8b683c9d65f5d94ded1e)(exp)<br>Breaks the compilation when the specified expression evaluates to false. |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplDebugFormatOut](#gad2f0bbf8e6603f85e2fee84b30444c6b) (const char \*format,...)<br>Writes the given formatted text into the debugger output stream. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplDebugOut](#ga04670a3054e1d837a3130da0b888899d) (const char \*text)<br>Writes the given text into the debugger output stream. |

<a name="details"></a>
## Detailed Description

This category contains assertion &amp; debug macro functions.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="ga63102ad9913c00f34ea320cab6f0a162"></a>
## fplAlwaysAssert

```c
#define fplAlwaysAssert ( exp)
```

Always crashes the application with a null-pointer assignment when the specified expression evaluates to false.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | exp | Expression to evaluate. |

Definition at line [3137](final__platform__layer_8h_source#l03137) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga966f7de1265d2a2114a2432f83ce7152"></a>
## fplAssert

```c
#define fplAssert ( exp)
```

Breaks with a runtime assertion when the specified expression evaluates to false.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | exp | Expression to evaluate. |

Definition at line [3123](final__platform__layer_8h_source#l03123) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gab77f42de2da51309d5d57f03b9dd6fc6"></a>
## fplAssertPtr

```c
#define fplAssertPtr ( ptr)
```

Breaks when the specified pointer is null.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | ptr | Pointer to evaluate. |

Definition at line [3144](final__platform__layer_8h_source#l03144) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gab824a68efaf8cca5331f8b8979fd3a11"></a>
## fplDebugBreak

```c
#define fplDebugBreak ( )
```

Stops the debugger on this line always.

Definition at line [3186](final__platform__layer_8h_source#l03186) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga7f62d3b323ce8b683c9d65f5d94ded1e"></a>
## fplStaticAssert

```c
#define fplStaticAssert ( exp)
```

Breaks the compilation when the specified expression evaluates to false.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | exp | Expression to evaluate. |

Definition at line [3130](final__platform__layer_8h_source#l03130) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-func-members"></a>
## Function Documentation

<a name="gad2f0bbf8e6603f85e2fee84b30444c6b"></a>
## fplDebugFormatOut()

```c
fpl_common_api void fplDebugFormatOut ( const char * format, ... )
```

Writes the given formatted text into the debugger output stream.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | format | The format used for writing into the debugger output stream. |
| \[in\] | ... | The dynamic arguments used for formatting the text. |

> **Note:** This function will only work in IDEs such as MSVC.

> **See also:** [Output to the Debug-Console](page_category_logging#subsection_category_logging_debug_out)

<a name="ga04670a3054e1d837a3130da0b888899d"></a>
## fplDebugOut()

```c
fpl_platform_api void fplDebugOut ( const char * text)
```

Writes the given text into the debugger output stream.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | text | The text to write into the debugger output stream. |

> **Note:** This function will only work in IDEs such as MSVC.

> **See also:** [Output to the Debug-Console](page_category_logging#subsection_category_logging_debug_out)
