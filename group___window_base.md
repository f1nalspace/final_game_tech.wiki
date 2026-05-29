# Window functions

This category contains functions for handling the window. [More...](#details)

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplWindowState](#ga56b305a3a99364bd850709a443303ab5) { <br> [fplWindowState_Unknown](#gga56b305a3a99364bd850709a443303ab5a2d8524e4841abbde5f95d001e4840c2e) , [fplWindowState_Normal](#gga56b305a3a99364bd850709a443303ab5a89908396b191dec639b377f5d6fcaa31) , [fplWindowState_Iconify](#gga56b305a3a99364bd850709a443303ab5ad272fafc3da69ec51ae01122105d7936) , [fplWindowState_Maximize](#gga56b305a3a99364bd850709a443303ab5ac1173899ca4eef051c6d9b7779e28599) , <br> [fplWindowState_Fullscreen](#gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48) <br> }<br>An enumeration containing the states of a window. [More...](#ga56b305a3a99364bd850709a443303ab5) |
| enum | [fplWindowVisibilityState](#gaf32d466296dea395f5822d43c732ec43) { [fplWindowVisibilityState_Unknown](#ggaf32d466296dea395f5822d43c732ec43a35a2880f24d1996e781a593951a63b60) , [fplWindowVisibilityState_Show](#ggaf32d466296dea395f5822d43c732ec43a76f341e39d8ed90513a613e5b750e7de) , [fplWindowVisibilityState_Hide](#ggaf32d466296dea395f5822d43c732ec43ae0e323992cfe6d93817cd1df9c42e7e4) }<br>An enumeration containing the visibility state of a window. [More...](#gaf32d466296dea395f5822d43c732ec43) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplDisableWindowFullscreen](#gad49d97c30a06d0aaf53759ee99aa3493) (void)<br>Switches the window back to window mode. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplEnableWindowFullscreen](#gaefd3cd826edb834a079a27871158d191) (void)<br>Enables fullscreen mode on the nearest display. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplGetWindowPosition](#ga1961b2f4baf8580f48894a496ea3a41f) ([fplWindowPosition](structfpl_window_position) \*outPos)<br>Retrieves the absolute window position. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplGetWindowSize](#ga78b0699f68b5467c4d73531f7dac5474) ([fplWindowSize](structfpl_window_size) \*outSize)<br>Retrieves the inner window size. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplWindowState](#ga56b305a3a99364bd850709a443303ab5) | [fplGetWindowState](#ga218d256f1927335e55ab9b4cc4879bdd) (void)<br>Gets the current window state. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplGetWindowTitle](#gadd6413872434e9d1a8cddf8bf5739c74) (char \*outTitle, const size_t maxOutTitleLength)<br>Retrieves the window title and writes it into the output string. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplIsWindowDecorated](#ga298318208aacc46eb58eb4fef0879f29) (void)<br>Gets the window decorated state as boolean. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplIsWindowFloating](#ga2b1ad4e0024377cbcaeb774913083fb5) (void)<br>Gets the window floating state as boolean. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplIsWindowFullscreen](#gaf3f31d732c775978eaab0cf802ce2ab6) (void)<br>Gets the window fullscreen state as boolean. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplIsWindowResizable](#ga5b0b4916968cd58b543b01efcc473256) (void)<br>Gets the window resizable state as boolean. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplIsWindowRunning](#ga76f2b0ad804d91af43b39d3b8146a2aa) (void)<br>Gets the window running state as a boolean. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplQueryCursorPosition](#ga84e0a0dc589164396dce1a1638691797) (int32_t \*outX, int32_t \*outY)<br>Queries the cursor position in screen coordinates, relative to the root screen. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplSetWindowCursorEnabled](#gac2d4811292d900c6cb3f6b56e78bb6ba) (const bool value)<br>Enables or disables the window cursor. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplSetWindowDecorated](#ga396ce33c4134eb80ec04bc3123c75566) (const bool value)<br>Enables or disables the window decoration (Titlebar, Border, etc.). |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplSetWindowFloating](#ga19df5c7d964a513e4ff52dcdd893a2a3) (const bool value)<br>Enables or disables the window floating (Top-most). |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSetWindowFullscreenRect](#ga1c13dc0085def72d17749128ef7307fa) (const bool value, const int32_t x, const int32_t y, const int32_t width, const int32_t height)<br>Enables or disables fullscreen mode based on the given rectangle. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSetWindowFullscreenSize](#ga8407f8d99693a530cc048d7f78bda811) (const bool value, const uint32_t fullscreenWidth, const uint32_t fullscreenHeight, const uint32_t refreshRate)<br>Enables or disables fullscreen mode based on the given size and the current display. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetWindowInputEvents](#gad07245acc264aa316a694d64d6d789ed) (const bool enabled)<br>Enables or disables the input events for the window entirely. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplSetWindowPosition](#ga60bf027f9703abfd35d9956232e815f8) (const int32_t left, const int32_t top)<br>Changes the window absolute position to the given coordinates. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplSetWindowResizeable](#ga3bad16c29203891c73407a99d2b75310) (const bool value)<br>Enables or disables the ability to resize the window. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplSetWindowSize](#gab09d97edc9af2f681d7520923ccc3513) (const uint32_t width, const uint32_t height)<br>Resizes the window to fit the inner size based on the given size. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplSetWindowState](#ga151b3527451508c434280d693a72c7ce) (const [fplWindowState](#ga56b305a3a99364bd850709a443303ab5) newState)<br>Changes the current window state. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplSetWindowTitle](#ga749691670c017b3f4bb28bd24e566f8c) (const char \*title)<br>Changes the window title to the given string. |
| <a name="ga6d8b16dd7710ccae49469df3fa49cbc2"></a> [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | **fplWindowShutdown** (void)<br>Closes the window and stops the event loop. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplWindowUpdate](#ga34a1b00f8242ccf7359f7037353aecc6) (void)<br>Clears the internal event queue and updates input devices if needed. |

<a name="details"></a>
## Detailed Description

This category contains functions for handling the window.

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="ga56b305a3a99364bd850709a443303ab5"></a>
## fplWindowState

```c
enum fplWindowState
```

An enumeration containing the states of a window.

| Name | Description |
|---|---|
| <a name="gga56b305a3a99364bd850709a443303ab5a2d8524e4841abbde5f95d001e4840c2e"></a>fplWindowState_Unknown | Unknown state. |
| <a name="gga56b305a3a99364bd850709a443303ab5a89908396b191dec639b377f5d6fcaa31"></a>fplWindowState_Normal | Normal window state. |
| <a name="gga56b305a3a99364bd850709a443303ab5ad272fafc3da69ec51ae01122105d7936"></a>fplWindowState_Iconify | Iconify/Minimize window state. |
| <a name="gga56b305a3a99364bd850709a443303ab5ac1173899ca4eef051c6d9b7779e28599"></a>fplWindowState_Maximize | Maximize window state. |
| <a name="gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48"></a>fplWindowState_Fullscreen | Fullscreen state. |

Definition at line [9883](final__platform__layer_8h_source#l09883) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gaf32d466296dea395f5822d43c732ec43"></a>
## fplWindowVisibilityState

```c
enum fplWindowVisibilityState
```

An enumeration containing the visibility state of a window.

| Name | Description |
|---|---|
| <a name="ggaf32d466296dea395f5822d43c732ec43a35a2880f24d1996e781a593951a63b60"></a>fplWindowVisibilityState_Unknown | Unknown state. |
| <a name="ggaf32d466296dea395f5822d43c732ec43a76f341e39d8ed90513a613e5b750e7de"></a>fplWindowVisibilityState_Show | Window is visible. |
| <a name="ggaf32d466296dea395f5822d43c732ec43ae0e323992cfe6d93817cd1df9c42e7e4"></a>fplWindowVisibilityState_Hide | Window is hidden. |

Definition at line [9900](final__platform__layer_8h_source#l09900) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-func-members"></a>
## Function Documentation

<a name="gad49d97c30a06d0aaf53759ee99aa3493"></a>
## fplDisableWindowFullscreen()

```c
fpl_platform_api bool fplDisableWindowFullscreen ( void )
```

Switches the window back to window mode.

> **Returns:** Returns true when the window was changed to window mode, false otherwise.

> **Attention:** This will not alter the display resolution or the refresh rate.

<a name="gaefd3cd826edb834a079a27871158d191"></a>
## fplEnableWindowFullscreen()

```c
fpl_platform_api bool fplEnableWindowFullscreen ( void )
```

Enables fullscreen mode on the nearest display.

> **Returns:** Returns true when the window was changed to fullscreen, false otherwise.

> **Attention:** This will not alter the display resolution or the refresh rate.

<a name="ga1961b2f4baf8580f48894a496ea3a41f"></a>
## fplGetWindowPosition()

```c
fpl_platform_api bool fplGetWindowPosition ( fplWindowPosition * outPos)
```

Retrieves the absolute window position.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outPos | Reference to the window position structure [fplWindowPosition](structfpl_window_position). |

> **Returns:** Returns true when we got the position, false otherwise.

<a name="ga78b0699f68b5467c4d73531f7dac5474"></a>
## fplGetWindowSize()

```c
fpl_platform_api bool fplGetWindowSize ( fplWindowSize * outSize)
```

Retrieves the inner window size.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outSize | Reference to the window size structure. |

> **Returns:** Returns true when we got the inner size from the current window, false otherwise.

<a name="ga218d256f1927335e55ab9b4cc4879bdd"></a>
## fplGetWindowState()

```c
fpl_platform_api fplWindowState fplGetWindowState ( void )
```

Gets the current window state.

> **Returns:** Returns the current window state.

<a name="gadd6413872434e9d1a8cddf8bf5739c74"></a>
## fplGetWindowTitle()

```c
fpl_common_api size_t fplGetWindowTitle ( char * outTitle, const size_t maxOutTitleLength )
```

Retrieves the window title and writes it into the output string.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outTitle | The output title string (may be null to query the required size only). |
| \[in\] | maxOutTitleLength | The maximum length of the output title. |

> **Returns:** Returns the total number of characters required (excluding NUL). Returns 0 on hard error or when the buffer is too small.

<a name="ga298318208aacc46eb58eb4fef0879f29"></a>
## fplIsWindowDecorated()

```c
fpl_platform_api bool fplIsWindowDecorated ( void )
```

Gets the window decorated state as boolean.

> **Returns:** Returns true when the window is decorated, false otherwise.

<a name="ga2b1ad4e0024377cbcaeb774913083fb5"></a>
## fplIsWindowFloating()

```c
fpl_platform_api bool fplIsWindowFloating ( void )
```

Gets the window floating state as boolean.

> **Returns:** Returns true when the window is floating, false otherwise.

<a name="gaf3f31d732c775978eaab0cf802ce2ab6"></a>
## fplIsWindowFullscreen()

```c
fpl_platform_api bool fplIsWindowFullscreen ( void )
```

Gets the window fullscreen state as boolean.

> **Returns:** Returns true when the window is in fullscreen mode, false otherwise.

<a name="ga5b0b4916968cd58b543b01efcc473256"></a>
## fplIsWindowResizable()

```c
fpl_platform_api bool fplIsWindowResizable ( void )
```

Gets the window resizable state as boolean.

> **Returns:** Returns true when the window is resizable, false otherwise.

<a name="ga76f2b0ad804d91af43b39d3b8146a2aa"></a>
## fplIsWindowRunning()

```c
fpl_platform_api bool fplIsWindowRunning ( void )
```

Gets the window running state as a boolean.

> **Returns:** Returns true when the window is running, false otherwise.

<a name="ga84e0a0dc589164396dce1a1638691797"></a>
## fplQueryCursorPosition()

```c
fpl_platform_api bool fplQueryCursorPosition ( int32_t * outX, int32_t * outY )
```

Queries the cursor position in screen coordinates, relative to the root screen.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outX | Reference to the outgoing X position. |
| \[out\] | outY | Reference to the outgoing Y position. |

<a name="gac2d4811292d900c6cb3f6b56e78bb6ba"></a>
## fplSetWindowCursorEnabled()

```c
fpl_platform_api void fplSetWindowCursorEnabled ( const bool value)
```

Enables or disables the window cursor.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | The new cursor visibility state. |

<a name="ga396ce33c4134eb80ec04bc3123c75566"></a>
## fplSetWindowDecorated()

```c
fpl_platform_api void fplSetWindowDecorated ( const bool value)
```

Enables or disables the window decoration (Titlebar, Border, etc.).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | The new decorated state. |

<a name="ga19df5c7d964a513e4ff52dcdd893a2a3"></a>
## fplSetWindowFloating()

```c
fpl_platform_api void fplSetWindowFloating ( const bool value)
```

Enables or disables the window floating (Top-most).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | The new floating state. |

<a name="ga1c13dc0085def72d17749128ef7307fa"></a>
## fplSetWindowFullscreenRect()

```c
fpl_platform_api bool fplSetWindowFullscreenRect ( const bool value, const int32_t x, const int32_t y, const int32_t width, const int32_t height )
```

Enables or disables fullscreen mode based on the given rectangle.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | The new fullscreen state. |
| \[in\] | x | The left position in virtual screen coordinates. |
| \[in\] | y | The top position in virtual screen coordinates. |
| \[in\] | width | The width in virtual screen coordinates. |
| \[in\] | height | The height in virtual screen coordinates. |

> **Returns:** Returns true when the window was changed to the rectangle, false otherwise.

> **Attention:** This will not alter the display resolution or the refresh rate.

<a name="ga8407f8d99693a530cc048d7f78bda811"></a>
## fplSetWindowFullscreenSize()

```c
fpl_platform_api bool fplSetWindowFullscreenSize ( const bool value, const uint32_t fullscreenWidth, const uint32_t fullscreenHeight, const uint32_t refreshRate )
```

Enables or disables fullscreen mode based on the given size and the current display.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | The new fullscreen state. |
| \[in\] | fullscreenWidth | The fullscreen width in screen units. When set to zero the current display position is used. |
| \[in\] | fullscreenHeight | The fullscreen height in screen units. When set to zero the current display position is used. |
| \[in\] | refreshRate | The refresh rate in Hz. When set to zero the current display setting is used. |

> **Returns:** Returns true when the window was changed to the desired fullscreen mode, false otherwise.

> **Attention:** This may alter the display resolution or the refresh rate.

<a name="gad07245acc264aa316a694d64d6d789ed"></a>
## fplSetWindowInputEvents()

```c
fpl_common_api void fplSetWindowInputEvents ( const bool enabled)
```

Enables or disables the input events for the window entirely.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | enabled | If set to true, the input events are processed; if false, no input events are handled. |

> **Note:** The text input event is always handled, regardless of this setting.

<a name="ga60bf027f9703abfd35d9956232e815f8"></a>
## fplSetWindowPosition()

```c
fpl_platform_api void fplSetWindowPosition ( const int32_t left, const int32_t top )
```

Changes the window absolute position to the given coordinates.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | left | The left position in screen units. |
| \[in\] | top | The top position in screen units. |

<a name="ga3bad16c29203891c73407a99d2b75310"></a>
## fplSetWindowResizeable()

```c
fpl_platform_api void fplSetWindowResizeable ( const bool value)
```

Enables or disables the ability to resize the window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | The new resizable state. |

<a name="gab09d97edc9af2f681d7520923ccc3513"></a>
## fplSetWindowSize()

```c
fpl_platform_api void fplSetWindowSize ( const uint32_t width, const uint32_t height )
```

Resizes the window to fit the inner size based on the given size.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | width | The width in screen units. |
| \[in\] | height | The height in screen units. |

<a name="ga151b3527451508c434280d693a72c7ce"></a>
## fplSetWindowState()

```c
fpl_platform_api bool fplSetWindowState ( const fplWindowState newState)
```

Changes the current window state.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | newState | The new window state. |

> **Returns:** Returns true when the window state was changed, false otherwise.

<a name="ga749691670c017b3f4bb28bd24e566f8c"></a>
## fplSetWindowTitle()

```c
fpl_platform_api void fplSetWindowTitle ( const char * title)
```

Changes the window title to the given string.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | title | The title string. |

<a name="ga34a1b00f8242ccf7359f7037353aecc6"></a>
## fplWindowUpdate()

```c
fpl_platform_api bool fplWindowUpdate ( void )
```

Clears the internal event queue and updates input devices if needed.

> **Returns:** Returns true when the window is still active, false otherwise.
