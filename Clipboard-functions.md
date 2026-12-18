This category contains functions for reading/writing clipboard data. [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplClipboardGetText](#ga674da380c99eb5fa94a4b97dfcaa2318) (char \*dest, const size_t maxDestLen)<br>Retrieves the current clipboard text, of any size. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplClipboardSetText](#ga79792ed5baaecc432c56c9648b8ecaae) (const char \*text)<br>Overwrites the current clipboard text with the given one. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplClipboardSetTextLen](#gabf756d30dafdefc8aa59b1151792c54c) (const char \*text, const size_t textLen)<br>Overwrites the current clipboard text with the given one, limited by the number of characters. |

<a name="details"></a>
## Detailed Description

This category contains functions for reading/writing clipboard data.

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga674da380c99eb5fa94a4b97dfcaa2318"></a>
## fplClipboardGetText()

```c
fpl_platform_api size_t fplClipboardGetText ( char * dest, const size_t maxDestLen )
```

Retrieves the current clipboard text, of any size.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | dest | The destination string buffer to write the clipboard text into or fpl_null to query the required size only. |
| \[in\] | maxDestLen | The total number of characters available in the destination buffer, including the null-terminator. |

> **Returns:** Returns the number of characters required, excluding the null-terminator, or zero when the clipboard has no text, the buffer is too small or the transfer failed.

> **Note:** This follows the output buffer contract described in the file header - pass fpl_null as destination to get the size first and then call it a second time with a buffer of that size plus one.

The clipboard is read from the system on every call, so the size query and the actual read never disagree when another application changes the clipboard in between.

Without
> 
> [fplInitFlags_Window](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b)
> there is no clipboard and zero is returned.

<a name="ga79792ed5baaecc432c56c9648b8ecaae"></a>
## fplClipboardSetText()

```c
fpl_common_api bool fplClipboardSetText ( const char * text)
```

Overwrites the current clipboard text with the given one.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | text | The new clipboard string. |

> **Returns:** Returns true when the text in the clipboard was changed, false otherwise.

> **See also:** [fplClipboardSetTextLen](#gabf756d30dafdefc8aa59b1151792c54c)

<a name="gabf756d30dafdefc8aa59b1151792c54c"></a>
## fplClipboardSetTextLen()

```c
fpl_platform_api bool fplClipboardSetTextLen ( const char * text, const size_t textLen )
```

Overwrites the current clipboard text with the given one, limited by the number of characters.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | text | The new clipboard string, it does not need to be null-terminated. |
| \[in\] | textLen | The number of characters to take from the text, excluding the null-terminator. |

> **Returns:** Returns true when the text in the clipboard was changed, false otherwise.

> **Note:** There is no size limit, the text is stored in dynamically allocated memory and served in chunks when the system requires it.

Without
> 
> [fplInitFlags_Window](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b)
> there is no clipboard and false is returned.
