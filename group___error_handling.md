# Error Handling

This category contains functions for handling errors. [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplErrorsClear](#ga1c139317ebb30833db99e6466c42400d) (void)<br>Clears all the current errors in the platform. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplGetErrorByIndex](#ga34275be7de210f6ce83999abf36ff7f7) (const size_t index)<br>Gets the last error string from the given index. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplGetErrorCount](#gadcc7311b9360443219beb3670107b16b) (void)<br>Gets the count of total last errors. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplGetLastError](#gab38a001e602177b8463df215bff5e779) (void)<br>Gets the last internal error string. |

<a name="details"></a>
## Detailed Description

This category contains functions for handling errors.

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga1c139317ebb30833db99e6466c42400d"></a>
## fplErrorsClear()

```c
fpl_common_api void fplErrorsClear ( void )
```

Clears all the current errors in the platform.

> **Note:** This function can be called regardless of the initialization state!

> **See also:** [Clearing the errors](page_category_errorhandling#section_category_errorhandling_clear)

<a name="ga34275be7de210f6ce83999abf36ff7f7"></a>
## fplGetErrorByIndex()

```c
fpl_common_api const char * fplGetErrorByIndex ( const size_t index)
```

Gets the last error string from the given index.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | index | The index of the error. |

> **Returns:** Returns the last error string from the given index or an empty string when there was no error.

> **Note:** This function can be called regardless of the initialization state!

> **See also:** [Get error by index](page_category_errorhandling#section_category_errorhandling_getbyindex)

<a name="gadcc7311b9360443219beb3670107b16b"></a>
## fplGetErrorCount()

```c
fpl_common_api size_t fplGetErrorCount ( void )
```

Gets the count of total last errors.

> **Returns:** Returns the number of last errors or zero when there was no error.

> **Note:** This function can be called regardless of the initialization state!

> **See also:** [Was there an error?](page_category_errorhandling#section_category_errorhandling_count)

<a name="gab38a001e602177b8463df215bff5e779"></a>
## fplGetLastError()

```c
fpl_common_api const char * fplGetLastError ( void )
```

Gets the last internal error string.

> **Returns:** Returns the last error string or an empty string when there was no error.

> **Note:** This function can be called regardless of the initialization state!

> **See also:** [Get latest error](page_category_errorhandling#section_category_errorhandling_getlatest)
