This category contains functions for handling multiple monitors. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplDisplayInfo](fplDisplayInfo-Struct-Reference)<br>A struct containing information about a display. [More...](fplDisplayInfo-Struct-Reference#details) |
| struct | [fplDisplayMode](fplDisplayMode-Struct-Reference)<br>A structure containing one set of display mode settings, such as size, refresh rate, etc. [More...](fplDisplayMode-Struct-Reference#details) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplGetCurrentDisplayMode](#ga26e95313061f01084363e126116946f2) (const char \*id, [fplDisplayMode](fplDisplayMode-Struct-Reference) \*outMode)<br>Gets the display mode that is active right now on the given display id. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplGetDisplayCount](#gaaf6c5b8b17fc8d472d0e829771ed60f9) (void)<br>Gets the number of active displays. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplGetDisplayFromPosition](#ga0118b8774700017406cd6eaf4a9c143c) (const int32_t x, const int32_t y, [fplDisplayInfo](fplDisplayInfo-Struct-Reference) \*outInfo)<br>Finds the display from a cursor position and retrieves the information for it. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplGetDisplayModes](#ga279945ab7ec239f48eed3a4673ce8cb6) (const char \*id, [fplDisplayMode](fplDisplayMode-Struct-Reference) \*outModes, const size_t maxDisplayModeCount)<br>Gets the information about the available display modes for the given display id. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplGetDisplays](#ga0db7b2413a3e46e91cc61f9cad8be7fd) ([fplDisplayInfo](fplDisplayInfo-Struct-Reference) \*outDisplays, const size_t maxDisplayCount)<br>Gets information about all active displays. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplGetPrimaryDisplay](#gabcb880f3decf56c2827973065fe7e06a) ([fplDisplayInfo](fplDisplayInfo-Struct-Reference) \*outInfo)<br>Gets information about the primary display. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplGetWindowDisplay](#ga35c473ca4b41a703233a8014a9259b2d) ([fplDisplayInfo](fplDisplayInfo-Struct-Reference) \*outInfo)<br>Gets information about the display for the FPL window. |

<a name="details"></a>
## Detailed Description

This category contains functions for handling multiple monitors.

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga26e95313061f01084363e126116946f2"></a>
## fplGetCurrentDisplayMode()

```c
fpl_platform_api bool fplGetCurrentDisplayMode ( const char * id, fplDisplayMode * outMode )
```

Gets the display mode that is active right now on the given display id.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | id | The display id. |
| \[out\] | outMode | Reference to the display mode [fplDisplayMode](fplDisplayMode-Struct-Reference). |

> **Returns:** Returns true when the display and its active mode were found, false otherwise.

> **Note:** \[Win32\] The exact rate comes from QueryDisplayConfig() (Windows 7 or higher), older versions report whole Hz only.

\[X11\] Under XWayland the mode comes from the kernel like in
> 
> [fplGetDisplayModes()](#ga279945ab7ec239f48eed3a4673ce8cb6)
> . Without RandR the size of the screen is returned with a refresh rate of zero.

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

> **Note:** \[Win32\] The mode list only knows whole Hz, refreshRateMillihertz is refreshRate \* 1000 there. Use
> 
> [fplGetCurrentDisplayMode()](#ga26e95313061f01084363e126116946f2)
> for the exact rate of the active mode.

\[X11\] Under XWayland the RandR modes are made up from the current Wayland mode, so FPL reads the modes of the connector with the same name from the kernel (DRM/KMS, libdrm loaded at runtime). Without libdrm, without access to /dev/dri/card\* or with FPL_NO_X11_DRM the made-up RandR modes are returned.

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

<a name="ga35c473ca4b41a703233a8014a9259b2d"></a>
## fplGetWindowDisplay()

```c
fpl_common_api bool fplGetWindowDisplay ( fplDisplayInfo * outInfo)
```

Gets information about the display for the FPL window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outInfo | Reference to the display information structure [fplDisplayInfo](fplDisplayInfo-Struct-Reference). |

> **Returns:** Returns true when the display for the window was found, false otherwise.
