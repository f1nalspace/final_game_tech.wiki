This category contains functions for handling multiple monitors. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplDisplayInfo](fplDisplayInfo-Struct-Reference)<br>A struct containing information about a display. [More...](fplDisplayInfo-Struct-Reference#details) |
| struct | [fplDisplayMode](fplDisplayMode-Struct-Reference)<br>A structure containing one set of display mode settings, such as size, refresh rate, etc. [More...](fplDisplayMode-Struct-Reference#details) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplGetDisplayCount](#gaaf6c5b8b17fc8d472d0e829771ed60f9) (void)<br>Gets the number of active displays. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplGetDisplayFromPosition](#ga0118b8774700017406cd6eaf4a9c143c) (const int32_t x, const int32_t y, [fplDisplayInfo](fplDisplayInfo-Struct-Reference) \*outInfo)<br>Finds the display from a cursor position and retrieves the information for it. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplGetDisplayModes](#ga279945ab7ec239f48eed3a4673ce8cb6) (const char \*id, [fplDisplayMode](fplDisplayMode-Struct-Reference) \*outModes, const size_t maxDisplayModeCount)<br>Gets the information about the available display modes for the given display id. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplGetDisplays](#ga0db7b2413a3e46e91cc61f9cad8be7fd) ([fplDisplayInfo](fplDisplayInfo-Struct-Reference) \*outDisplays, const size_t maxDisplayCount)<br>Gets information about all active displays. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplGetPrimaryDisplay](#gabcb880f3decf56c2827973065fe7e06a) ([fplDisplayInfo](fplDisplayInfo-Struct-Reference) \*outInfo)<br>Gets information about the primary display. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplGetWindowDisplay](#ga819a1f251a7f71c2cd4baec12d807174) ([fplDisplayInfo](fplDisplayInfo-Struct-Reference) \*outInfo)<br>Gets information about the display for the FPL window. |

<a name="details"></a>
## Detailed Description

This category contains functions for handling multiple monitors.

<a name="doc-func-members"></a>
## Function Documentation

<a name="gaaf6c5b8b17fc8d472d0e829771ed60f9"></a>
## fplGetDisplayCount()

```c
fpl_platform_api size_t fplGetDisplayCount ( void )
```

Gets the number of active displays.

> **Returns:** Returns the number of active displays.

<a name="ga0118b8774700017406cd6eaf4a9c143c"></a>
## fplGetDisplayFromPosition()

```c
fpl_platform_api bool fplGetDisplayFromPosition ( const int32_t x, const int32_t y, fplDisplayInfo * outInfo )
```

Finds the display from a cursor position and retrieves the information for it.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | x | The x position in screen coordinates. |
| \[in\] | y | The y position in screen coordinates. |
| \[out\] | outInfo | Reference to the display information structure [fplDisplayInfo](fplDisplayInfo-Struct-Reference). |

> **Returns:** Returns true when the display was found, false otherwise.

<a name="ga279945ab7ec239f48eed3a4673ce8cb6"></a>
## fplGetDisplayModes()

```c
fpl_platform_api size_t fplGetDisplayModes ( const char * id, fplDisplayMode * outModes, const size_t maxDisplayModeCount )
```

Gets the information about the available display modes for the given display id.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | id | The display id. |
| \[out\] | outModes | The array of display modes [fplDisplayMode](fplDisplayMode-Struct-Reference). |
| \[in\] | maxDisplayModeCount | The maximum number of display modes available in the output array. |

> **Returns:** Returns the number of found display modes.

<a name="ga0db7b2413a3e46e91cc61f9cad8be7fd"></a>
## fplGetDisplays()

```c
fpl_platform_api size_t fplGetDisplays ( fplDisplayInfo * outDisplays, const size_t maxDisplayCount )
```

Gets information about all active displays.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outDisplays | The output array of display information structures [fplDisplayInfo](fplDisplayInfo-Struct-Reference). |
| \[in\] | maxDisplayCount | The maximum number of display infos available in the output array. |

> **Returns:** Returns the total number of active displays.

<a name="gabcb880f3decf56c2827973065fe7e06a"></a>
## fplGetPrimaryDisplay()

```c
fpl_platform_api bool fplGetPrimaryDisplay ( fplDisplayInfo * outInfo)
```

Gets information about the primary display.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outInfo | Reference to the display information structure [fplDisplayInfo](fplDisplayInfo-Struct-Reference). |

> **Returns:** Returns true when the primary display was found, false otherwise.

<a name="ga819a1f251a7f71c2cd4baec12d807174"></a>
## fplGetWindowDisplay()

```c
fpl_platform_api bool fplGetWindowDisplay ( fplDisplayInfo * outInfo)
```

Gets information about the display for the FPL window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outInfo | Reference to the display information structure [fplDisplayInfo](fplDisplayInfo-Struct-Reference). |

> **Returns:** Returns true when the display for the window was found, false otherwise.
