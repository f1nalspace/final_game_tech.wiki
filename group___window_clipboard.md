# Clipboard functions

This category contains functions for reading/writing clipboard data. [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplGetClipboardText](#gaf2d578efae41dd4abe1eb8e4bbebfe55) (char \*dest, const uint32_t maxDestLen)<br>Retrieves the current clipboard text. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSetClipboardText](#gaa390719b3e282544b468dfa1c90fc963) (const char \*text)<br>Overwrites the current clipboard text with the given one. |

<a name="details"></a>
## Detailed Description

This category contains functions for reading/writing clipboard data.

<a name="doc-func-members"></a>
## Function Documentation

<a name="gaf2d578efae41dd4abe1eb8e4bbebfe55"></a>
## fplGetClipboardText()

```c
fpl_platform_api bool fplGetClipboardText ( char * dest, const uint32_t maxDestLen )
```

Retrieves the current clipboard text.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | dest | The destination string buffer to write the clipboard text into. |
| \[in\] | maxDestLen | The total number of characters available in the destination buffer. |

> **Returns:** Returns true when the clipboard contained text which is copied into the destination buffer, false otherwise.

<a name="gaa390719b3e282544b468dfa1c90fc963"></a>
## fplSetClipboardText()

```c
fpl_platform_api bool fplSetClipboardText ( const char * text)
```

Overwrites the current clipboard text with the given one.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | text | The new clipboard string. |

> **Returns:** Returns true when the text in the clipboard was changed, false otherwise.
