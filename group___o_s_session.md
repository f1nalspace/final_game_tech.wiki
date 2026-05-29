# Session Infos

This category contains functions for retrieving current session information, such as username, etc. [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplSessionGetUsername](#ga34fbed2416eeaa2e43de72f274fa6f2b) (char \*nameBuffer, const size_t maxNameBufferLen)<br>Gets the username of the current logged-in user from the session. |

<a name="details"></a>
## Detailed Description

This category contains functions for retrieving current session information, such as username, etc.

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga34fbed2416eeaa2e43de72f274fa6f2b"></a>
## fplSessionGetUsername()

```c
fpl_platform_api size_t fplSessionGetUsername ( char * nameBuffer, const size_t maxNameBufferLen )
```

Gets the username of the current logged-in user from the session.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | nameBuffer | The target character buffer. |
| \[in\] | maxNameBufferLen | The max length of the target character buffer. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator

> **See also:** [Get current username](page_category_platform#section_category_platform_os_username)
