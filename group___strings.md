# String functions

This category contains tons of functions for converting/manipulating strings. [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplCopyString](#ga5962d6bcc6da412398dcee8a252863a0) (const char \*source, char \*dest, const size_t maxDestLen)<br>Copies the given source string into a destination string. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplCopyStringLen](#ga21164b23587c1b6a044f0c51b5b80525) (const char \*source, const size_t sourceLen, char \*dest, const size_t maxDestLen)<br>Copies the given source string with a constrained length into a destination string. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplEnforcePathSeparator](#gaa11a70a391fb0940acfe2ddb09ce8bb8) (char \*path)<br>Ensures that the given string always ends with a path separator. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplEnforcePathSeparatorLen](#ga49f6fb48a18b7cd1d95c1c8fadefe6cd) (char \*path, size_t maxPathLen)<br>Ensures that the given string always ends with a path separator with length constrained. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplGetStringLength](#gaf858f74893219ea4a069e3337a94bcca) (const char \*str)<br>Counts the number of characters without including the zero terminator. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplIsStringEqual](#gaaa23b87cfb9da2a34fa557db03efaae7) (const char \*a, const char \*b)<br>Compares two strings and returns a boolean indicating the equality. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplIsStringEqualLen](#ga3cac34c5efe27212716f7571031dc2f3) (const char \*a, const size_t aLen, const char \*b, const size_t bLen)<br>Compares two strings with constrained lengths and returns a boolean indicating the equality. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplIsStringMatchWildcard](#gaf7838a36f52c0eab99fb9e7ba58539b9) (const char \*source, const char \*wildcard)<br>Matches the given string by the given wildcard and returns a boolean indicating the match. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplS32ToString](#ga71b4568af27dff774e9ee403b691f713) (const int32_t value, char \*buffer, const size_t maxBufferLen)<br>Converts the given 32-bit integer value into a string. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplStringAppend](#ga2a435c501bebf7d9490f388060386ec5) (const char \*appended, char \*buffer, size_t maxBufferLen)<br>Appends the source string to the given buffer. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplStringAppendLen](#ga944b2e879a4cd6e84b0471ef0bce22f5) (const char \*appended, const size_t appendedLen, char \*buffer, size_t maxBufferLen)<br>Appends the source string to the given buffer constrained by length. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplStringFormat](#gae371df0cc5490847243c133d7e687036) (char \*destBuffer, const size_t maxDestBufferLen, const char \*format,...)<br>Fills out the given destination string buffer with a formatted string, using the format specifier and variable arguments. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplStringFormatArgs](#ga0af20dfb3b46269c49c910dd2caedbfe) (char \*destBuffer, const size_t maxDestBufferLen, const char \*format, va_list argList)<br>Fills out the given destination string buffer with a formatted string, using the format specifier and the arguments list. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) int32_t | [fplStringToS32](#gafb7a7c9bf1ca4a3a675eac0c1b667670) (const char \*str)<br>Converts the given string into a 32-bit integer. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) int32_t | [fplStringToS32Len](#ga66d6f3969f551b51270c25f4b488a6db) (const char \*str, const size_t len)<br>Converts the given string into a 32-bit integer constrained by string length. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplTryStringToS32](#ga0a3c8368ed82bbfb81ce7e1ab63f472e) (const char \*str, int32_t \*outValue)<br>Try to convert the given NUL-terminated string into a 32-bit integer. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplTryStringToS32Len](#ga4fbcc718ac7b17f27bd03e21f3702918) (const char \*str, const size_t len, int32_t \*outValue)<br>Try to convert the given string into a 32-bit integer constrained by string length. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplUTF8StringToWideString](#gae9765d4766bac84711c0f3ce87e0c19b) (const char \*utf8Source, const size_t utf8SourceLen, wchar_t \*wideDest, const size_t maxWideDestLen)<br>Converts the given 8-bit UTF-8 source ANSI string with length into a 16-bit wide string. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplWideStringToUTF8String](#gae882baa387a4e9e3cb21125343af8e3d) (const wchar_t \*wideSource, const size_t wideSourceLen, char \*utf8Dest, const size_t maxUtf8DestLen)<br>Converts the given 16-bit source wide string with length into an 8-bit UTF-8 ANSI string. |

<a name="details"></a>
## Detailed Description

This category contains tons of functions for converting/manipulating strings.

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga5962d6bcc6da412398dcee8a252863a0"></a>
## fplCopyString()

```c
fpl_common_api size_t fplCopyString ( const char * source, char * dest, const size_t maxDestLen )
```

Copies the given source string into a destination string.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | source | The source string. |
| \[in,out\] | dest | The destination string buffer (may be null to query the required size only). |
| \[in\] | maxDestLen | The total number of characters available in the destination buffer. |

> **Returns:** Returns the total number of characters required (excluding NUL). Returns 0 on hard error or when the buffer is too small.

> **Note:** Null terminator is always included when written.

<a name="ga21164b23587c1b6a044f0c51b5b80525"></a>
## fplCopyStringLen()

```c
fpl_common_api size_t fplCopyStringLen ( const char * source, const size_t sourceLen, char * dest, const size_t maxDestLen )
```

Copies the given source string with a constrained length into a destination string.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | source | The source string. |
| \[in\] | sourceLen | The number of characters to copy. |
| \[in,out\] | dest | The destination string buffer (may be null to query the required size only). |
| \[in\] | maxDestLen | The total number of characters available in the destination buffer. |

> **Returns:** Returns the total number of characters required (excluding NUL). Returns 0 on hard error or when the buffer is too small.

> **Note:** Null terminator is always included when written.

<a name="gaa11a70a391fb0940acfe2ddb09ce8bb8"></a>
## fplEnforcePathSeparator()

```c
fpl_common_api size_t fplEnforcePathSeparator ( char * path)
```

Ensures that the given string always ends with a path separator.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | path | The path string. |

> **Returns:** Returns the total number of characters of the resulting string (excluding NUL).

> **Note:** This function is unsafe as it does not know the maximum length of the string!

<a name="ga49f6fb48a18b7cd1d95c1c8fadefe6cd"></a>
## fplEnforcePathSeparatorLen()

```c
fpl_common_api size_t fplEnforcePathSeparatorLen ( char * path, size_t maxPathLen )
```

Ensures that the given string always ends with a path separator with length constrained.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | path | The target path string. |
| \[in\] | maxPathLen | The max length of the target path. |

> **Returns:** Returns the total number of characters required (excluding NUL).

> **Note:** Returns 0 if
> 
> `path`
> is null,
> 
> `maxPathLen`
> is 0, or the buffer is too small to hold the separator + NUL. The destination is left unmodified on too-small buffer.

<a name="gaf858f74893219ea4a069e3337a94bcca"></a>
## fplGetStringLength()

```c
fpl_common_api size_t fplGetStringLength ( const char * str)
```

Counts the number of characters without including the zero terminator.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | str | The string source. |

> **Returns:** Returns the number of characters of the given string or zero when the input string is null.

<a name="gaaa23b87cfb9da2a34fa557db03efaae7"></a>
## fplIsStringEqual()

```c
fpl_common_api bool fplIsStringEqual ( const char * a, const char * b )
```

Compares two strings and returns a boolean indicating the equality.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | a | The first string. |
| \[in\] | b | The second string. |

> **Returns:** Returns true when both strings are equal, false otherwise.

<a name="ga3cac34c5efe27212716f7571031dc2f3"></a>
## fplIsStringEqualLen()

```c
fpl_common_api bool fplIsStringEqualLen ( const char * a, const size_t aLen, const char * b, const size_t bLen )
```

Compares two strings with constrained lengths and returns a boolean indicating the equality.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | a | The first string. |
| \[in\] | aLen | The number of characters for the first string. |
| \[in\] | b | The second string. |
| \[in\] | bLen | The number of characters for the second string. |

> **Returns:** Returns true when both strings are equal, false otherwise.

> **Note:** Length parameters do not include the null-terminator!

<a name="gaf7838a36f52c0eab99fb9e7ba58539b9"></a>
## fplIsStringMatchWildcard()

```c
fpl_common_api bool fplIsStringMatchWildcard ( const char * source, const char * wildcard )
```

Matches the given string by the given wildcard and returns a boolean indicating the match.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | source | The source string. |
| \[in\] | wildcard | The wildcard string. |

> **Returns:** Returns true when the source string matches the wildcard, false otherwise.

<a name="ga71b4568af27dff774e9ee403b691f713"></a>
## fplS32ToString()

```c
fpl_common_api size_t fplS32ToString ( const int32_t value, char * buffer, const size_t maxBufferLen )
```

Converts the given 32-bit integer value into a string.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | The source value. |
| \[in\] | maxBufferLen | The maximum length of the buffer. |
| \[in,out\] | buffer | The target buffer. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator.

<a name="ga2a435c501bebf7d9490f388060386ec5"></a>
## fplStringAppend()

```c
fpl_common_api size_t fplStringAppend ( const char * appended, char * buffer, size_t maxBufferLen )
```

Appends the source string to the given buffer.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | appended | The appending source string. |
| \[in,out\] | buffer | The target buffer (may be null to query the required size only). |
| \[in\] | maxBufferLen | The max length of the target buffer. |

> **Returns:** Returns the total number of characters required (excluding NUL). Returns 0 on hard error or when the buffer is too small.

<a name="ga944b2e879a4cd6e84b0471ef0bce22f5"></a>
## fplStringAppendLen()

```c
fpl_common_api size_t fplStringAppendLen ( const char * appended, const size_t appendedLen, char * buffer, size_t maxBufferLen )
```

Appends the source string to the given buffer constrained by length.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | appended | The appending source string. |
| \[in\] | appendedLen | The length of the appending source string. |
| \[in,out\] | buffer | The target buffer (may be null to query the required size only). |
| \[in\] | maxBufferLen | The max length of the target buffer. |

> **Returns:** Returns the total number of characters required (excluding NUL). Returns 0 on hard error or when the buffer is too small (buffer is left untouched).

<a name="gae371df0cc5490847243c133d7e687036"></a>
## fplStringFormat()

```c
fpl_common_api size_t fplStringFormat ( char * destBuffer, const size_t maxDestBufferLen, const char * format, ... )
```

Fills out the given destination string buffer with a formatted string, using the format specifier and variable arguments.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | destBuffer | The destination string buffer. |
| \[in\] | maxDestBufferLen | The total number of characters available in the destination buffer. |
| \[in\] | format | The string format. |
| \[in\] | ... | The variable arguments. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator.

> **Note:** Follows C99 vsnprintf format specifiers. Returns the required length excluding NUL; returns 0 if destBuffer is too small.

<a name="ga0af20dfb3b46269c49c910dd2caedbfe"></a>
## fplStringFormatArgs()

```c
fpl_common_api size_t fplStringFormatArgs ( char * destBuffer, const size_t maxDestBufferLen, const char * format, va_list argList )
```

Fills out the given destination string buffer with a formatted string, using the format specifier and the arguments list.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | destBuffer | The destination string buffer. |
| \[in\] | maxDestBufferLen | The total number of characters available in the destination buffer. |
| \[in\] | format | The string format. |
| \[in\] | argList | The arguments list. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator.

> **Note:** Follows C99 vsnprintf format specifiers. Returns the required length excluding NUL; returns 0 if destBuffer is too small.

<a name="gafb7a7c9bf1ca4a3a675eac0c1b667670"></a>
## fplStringToS32()

```c
fpl_common_api int32_t fplStringToS32 ( const char * str)
```

Converts the given string into a 32-bit integer.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | str | The source string. |

> **Returns:** Returns a 32-bit integer converted from the given string. Overflow is clamped to INT32_MAX/INT32_MIN. Invalid input returns 0 — use
> 
> [fplTryStringToS32()](#ga0a3c8368ed82bbfb81ce7e1ab63f472e)
> to distinguish a valid "0" from an invalid string.

<a name="ga66d6f3969f551b51270c25f4b488a6db"></a>
## fplStringToS32Len()

```c
fpl_common_api int32_t fplStringToS32Len ( const char * str, const size_t len )
```

Converts the given string into a 32-bit integer constrained by string length.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | str | The source string. |
| \[in\] | len | The length of the source string. |

> **Returns:** Returns a 32-bit integer converted from the given string. Overflow is clamped to INT32_MAX/INT32_MIN. Invalid input returns 0 — use
> 
> [fplTryStringToS32Len()](#ga4fbcc718ac7b17f27bd03e21f3702918)
> to distinguish a valid "0" from an invalid string.

<a name="ga0a3c8368ed82bbfb81ce7e1ab63f472e"></a>
## fplTryStringToS32()

```c
fpl_common_api bool fplTryStringToS32 ( const char * str, int32_t * outValue )
```

Try to convert the given NUL-terminated string into a 32-bit integer.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | str | The source string. |
| \[out\] | outValue | Receives the converted value. On overflow, clamped to INT32_MAX/INT32_MIN. May be null to validate without retrieving the value. |

> **Returns:** Returns true if
> 
> `str`
> was a valid integer literal, false otherwise.

<a name="ga4fbcc718ac7b17f27bd03e21f3702918"></a>
## fplTryStringToS32Len()

```c
fpl_common_api bool fplTryStringToS32Len ( const char * str, const size_t len, int32_t * outValue )
```

Try to convert the given string into a 32-bit integer constrained by string length.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | str | The source string. |
| \[in\] | len | The length of the source string. |
| \[out\] | outValue | Receives the converted value. On overflow, clamped to INT32_MAX/INT32_MIN. May be null to validate without retrieving the value. |

> **Returns:** Returns true if
> 
> `str`
> was a valid integer literal (optional sign + at least one digit), false otherwise.

<a name="gae9765d4766bac84711c0f3ce87e0c19b"></a>
## fplUTF8StringToWideString()

```c
fpl_platform_api size_t fplUTF8StringToWideString ( const char * utf8Source, const size_t utf8SourceLen, wchar_t * wideDest, const size_t maxWideDestLen )
```

Converts the given 8-bit UTF-8 source ANSI string with length into a 16-bit wide string.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | utf8Source | The 8-bit source ANSI string. |
| \[in\] | utf8SourceLen | The number of characters of the UTF-8 source ANSI string. |
| \[in,out\] | wideDest | The 16-bit destination wide string buffer. |
| \[in\] | maxWideDestLen | The total number of characters available in the destination buffer. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator.

> **Note:** Null terminator is always included.

<a name="gae882baa387a4e9e3cb21125343af8e3d"></a>
## fplWideStringToUTF8String()

```c
fpl_platform_api size_t fplWideStringToUTF8String ( const wchar_t * wideSource, const size_t wideSourceLen, char * utf8Dest, const size_t maxUtf8DestLen )
```

Converts the given 16-bit source wide string with length into an 8-bit UTF-8 ANSI string.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | wideSource | The 16-bit source wide string. |
| \[in\] | wideSourceLen | The number of characters of the source wide string. |
| \[in,out\] | utf8Dest | The 8-bit destination ANSI string buffer. |
| \[in\] | maxUtf8DestLen | The total number of characters available in the destination buffer. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator.

> **Note:** Null terminator is always included.
