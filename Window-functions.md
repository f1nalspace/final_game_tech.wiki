This category contains functions for handling the window. [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplDisableWindowFullscreen](#ga079fd55f518bc1107478f09a4ef055c3) (void)<br>Switches the window back to window mode. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplEnableWindowFullscreen](#ga6e58033705de2284f1784fc51a317b1f) (void)<br>Enables fullscreen mode on the nearest display. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplGetWindowPosition](#gac6fe78abd4453e7649cf6c6cdde088f3) ([fplWindowPosition](fplWindowPosition-Struct-Reference) \*outPos)<br>Retrieves the absolute window position, the top-left corner of the frame on the screen. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplGetWindowSize](#ga94dce1f8388b1b69de23453b6e2f85d8) ([fplWindowSize](fplWindowSize-Struct-Reference) \*outSize)<br>Retrieves the inner window size. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplWindowState](Settings-Configurations#ga56b305a3a99364bd850709a443303ab5) | [fplGetWindowState](#ga6929ccb28820aed9bd6dfc2ea236e899) (void)<br>Gets the current window state. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplGetWindowTitle](#gadd6413872434e9d1a8cddf8bf5739c74) (char \*outTitle, const size_t maxOutTitleLength)<br>Retrieves the window title and writes it into the output string. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplWindowVisibilityState](Settings-Configurations#gaf32d466296dea395f5822d43c732ec43) | [fplGetWindowVisibility](#ga9877586583c22efd424bc90ec3c69ca5) (void)<br>Gets the current visibility of the window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplIsWindowDecorated](#gab6c84ffdfc7706c0cc62307ac5cdd198) (void)<br>Gets the window decorated state as boolean. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplIsWindowFloating](#ga457196f737ead750544c32cadfc6b81f) (void)<br>Gets the window floating state as boolean. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplIsWindowFullscreen](#ga7a72d292c49b355bc065c67ec6fd1c25) (void)<br>Gets the window fullscreen state as boolean. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplIsWindowKeyboardGrabbed](#gab69537bc3af9d5c87b0c21031b09460a) (void)<br>Gets the requested keyboard grab. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplIsWindowMouseGrabbed](#ga0ac18ea85c9a5ede259197d38bee211b) (void)<br>Gets the requested mouse grab. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplIsWindowRelativeMouse](#gaaa90668b48fe0fbdf1807ae6e22692ce) (void)<br>Gets the requested relative mouse mode. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplIsWindowResizable](#ga531689976618ac4d92a075fb634e99dd) (void)<br>Gets the window resizable state as boolean. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplIsWindowRunning](#ga2eb0e8f3ef2e649f3c094c9c667f5095) (void)<br>Gets the window running state as a boolean. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplQueryCursorPosition](#ga84e0a0dc589164396dce1a1638691797) (int32_t \*outX, int32_t \*outY)<br>Queries the cursor position in screen coordinates, relative to the root screen. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetWindowCursorEnabled](#ga66bbb54ac480126587d32450a6593bc1) (const bool value)<br>Enables or disables the window cursor. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetWindowDecorated](#ga54d1760fed11eedaacbd1da68ad6ffd3) (const bool value)<br>Enables or disables the window decoration (Titlebar, Border, etc.). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetWindowFloating](#ga4e3a1e00084bc326b5a1177b73516d2c) (const bool value)<br>Enables or disables the window floating (Top-most). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplSetWindowFullscreenRect](#gab3086e9ca9c1bbebb2ef460d44e2ea56) (const bool value, const int32_t x, const int32_t y, const int32_t width, const int32_t height)<br>Enables or disables fullscreen mode based on the given rectangle. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplSetWindowFullscreenSize](#ga873459d22dbf4a753d2b81acbc653134) (const bool value, const uint32_t fullscreenWidth, const uint32_t fullscreenHeight, const uint32_t refreshRate)<br>Enables or disables fullscreen mode based on the given size and the current display. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetWindowInputEvents](#gad07245acc264aa316a694d64d6d789ed) (const bool enabled)<br>Enables or disables the input events for the window entirely. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplSetWindowKeyboardGrab](#ga232bf22b21e6d910be36162b53a5ec4e) (const bool enabled)<br>Grabs the keyboard, so system shortcuts like Alt+Tab, Super/Win, Alt+Esc, Ctrl+Esc and Alt+F4 go to the window instead of the window manager or the shell. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplSetWindowMouseGrab](#ga60f8a5478e2b0b3b0f5c0c64d3f2d11d) (const bool enabled)<br>Keeps the cursor inside the client area of the window, or lets it move freely again. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetWindowPosition](#ga3924b7af5ef9d165edf408a92dbdba80) (const int32_t left, const int32_t top)<br>Changes the window absolute position to the given coordinates. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplSetWindowRelativeMouse](#ga5583a4d771bcc4c6fa117f093ac5e6d4) (const bool enabled)<br>Enables or disables the relative mouse mode: the cursor is hidden and locked, and the move events carry the raw unaccelerated device movement in [fplMouseEvent::deltaX](fplMouseEvent-Struct-Reference#a80faa4b6b562e70a6dc1f5cbeb9bd241) and [fplMouseEvent::deltaY](fplMouseEvent-Struct-Reference#ab5555fcd55d07ec2fe6fa0ead85b607d). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetWindowResizeable](#ga674e4a092f00bafbd14d69d161f16d72) (const bool value)<br>Enables or disables the ability to resize the window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetWindowSize](#ga8feece36ac0a26f6aed88eda46ad7781) (const uint32_t width, const uint32_t height)<br>Resizes the window to fit the inner size based on the given size. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplSetWindowState](#ga8a43a188d25783c3e8956cdf0a8dadce) (const [fplWindowState](Settings-Configurations#ga56b305a3a99364bd850709a443303ab5) newState)<br>Changes the current window state. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetWindowTitle](#ga0324cd21d18f99d845ffc930bb0bb6be) (const char \*title)<br>Changes the window title to the given string. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplSetWindowVisibility](#ga9f395bf1464136b7d92fed4ef3ca6661) (const [fplWindowVisibilityState](Settings-Configurations#gaf32d466296dea395f5822d43c732ec43) newVisibility)<br>Shows or hides the window. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplWarpWindowCursor](#gad5bc6cc73de5cb8de249627e1a048b77) (const int32_t x, const int32_t y)<br>Moves the cursor to a position in window coordinates, the same coordinates the mouse events use. |
| <a name="ga6d8b16dd7710ccae49469df3fa49cbc2"></a> [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) void | **fplWindowShutdown** (void)<br>Closes the window and stops the event loop. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplWindowUpdate](#ga34a1b00f8242ccf7359f7037353aecc6) (void)<br>Clears the internal event queue and updates input devices if needed. |

<a name="details"></a>
## Detailed Description

This category contains functions for handling the window.

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga079fd55f518bc1107478f09a4ef055c3"></a>
## fplDisableWindowFullscreen()

```c
fpl_common_api bool fplDisableWindowFullscreen ( void )
```

Switches the window back to window mode.

> **Returns:** Returns true when the window was changed to window mode, false otherwise.

> **Attention:** This will not alter the display resolution or the refresh rate.

> **Note:** Fails while the window is hidden, use
> 
> [fplSetWindowState()](#ga8a43a188d25783c3e8956cdf0a8dadce)
> with
> 
> [fplWindowState_Fullscreen](Settings-Configurations#gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48)
> instead.

<a name="ga6e58033705de2284f1784fc51a317b1f"></a>
## fplEnableWindowFullscreen()

```c
fpl_common_api bool fplEnableWindowFullscreen ( void )
```

Enables fullscreen mode on the nearest display.

> **Returns:** Returns true when the window was changed to fullscreen, false otherwise.

> **Attention:** This will not alter the display resolution or the refresh rate.

> **Note:** Fails while the window is hidden, use
> 
> [fplSetWindowState()](#ga8a43a188d25783c3e8956cdf0a8dadce)
> with
> 
> [fplWindowState_Fullscreen](Settings-Configurations#gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48)
> instead.

<a name="gac6fe78abd4453e7649cf6c6cdde088f3"></a>
## fplGetWindowPosition()

```c
fpl_common_api bool fplGetWindowPosition ( fplWindowPosition * outPos)
```

Retrieves the absolute window position, the top-left corner of the frame on the screen.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outPos | Reference to the window position structure [fplWindowPosition](fplWindowPosition-Struct-Reference). |

> **Returns:** Returns true when we got the position, false otherwise.

> **Note:** The client area starts below the title bar and inside the border of the frame,
> 
> [fplWindowGetClientPositionMulti()](Window-functions-for-a-given-window#gab4ceee28d4f5569e5bd43078d88005a8)
> gives its position.

<a name="ga94dce1f8388b1b69de23453b6e2f85d8"></a>
## fplGetWindowSize()

```c
fpl_common_api bool fplGetWindowSize ( fplWindowSize * outSize)
```

Retrieves the inner window size.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outSize | Reference to the window size structure. |

> **Returns:** Returns true when we got the inner size from the current window, false otherwise.

<a name="ga6929ccb28820aed9bd6dfc2ea236e899"></a>
## fplGetWindowState()

```c
fpl_common_api fplWindowState fplGetWindowState ( void )
```

Gets the current window state.

> **Returns:** Returns the current window state.

> **Note:** For a hidden window this is the state it gets when it is shown again.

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

<a name="ga9877586583c22efd424bc90ec3c69ca5"></a>
## fplGetWindowVisibility()

```c
fpl_common_api fplWindowVisibilityState fplGetWindowVisibility ( void )
```

Gets the current visibility of the window.

> **Returns:** Returns
> 
> [fplWindowVisibilityState_Show](Settings-Configurations#ggaf32d466296dea395f5822d43c732ec43a76f341e39d8ed90513a613e5b750e7de)
> when the window is shown,
> 
> [fplWindowVisibilityState_Hide](Settings-Configurations#ggaf32d466296dea395f5822d43c732ec43ae0e323992cfe6d93817cd1df9c42e7e4)
> when it is hidden.

> **Note:** A minimized window still counts as shown.

<a name="gab6c84ffdfc7706c0cc62307ac5cdd198"></a>
## fplIsWindowDecorated()

```c
fpl_common_api bool fplIsWindowDecorated ( void )
```

Gets the window decorated state as boolean.

> **Returns:** Returns true when the window is decorated, false otherwise.

<a name="ga457196f737ead750544c32cadfc6b81f"></a>
## fplIsWindowFloating()

```c
fpl_common_api bool fplIsWindowFloating ( void )
```

Gets the window floating state as boolean.

> **Returns:** Returns true when the window is floating, false otherwise.

<a name="ga7a72d292c49b355bc065c67ec6fd1c25"></a>
## fplIsWindowFullscreen()

```c
fpl_common_api bool fplIsWindowFullscreen ( void )
```

Gets the window fullscreen state as boolean.

> **Returns:** Returns true when the window is in fullscreen mode, false otherwise.

<a name="gab69537bc3af9d5c87b0c21031b09460a"></a>
## fplIsWindowKeyboardGrabbed()

```c
fpl_common_api bool fplIsWindowKeyboardGrabbed ( void )
```

Gets the requested keyboard grab.

> **Returns:** Returns true when the keyboard grab is requested, even while it is not active because the window has no focus.

<a name="ga0ac18ea85c9a5ede259197d38bee211b"></a>
## fplIsWindowMouseGrabbed()

```c
fpl_common_api bool fplIsWindowMouseGrabbed ( void )
```

Gets the requested mouse grab.

> **Returns:** Returns true when the mouse grab is requested, even while it is not active because the window has no focus.

<a name="gaaa90668b48fe0fbdf1807ae6e22692ce"></a>
## fplIsWindowRelativeMouse()

```c
fpl_common_api bool fplIsWindowRelativeMouse ( void )
```

Gets the requested relative mouse mode.

> **Returns:** Returns true when the relative mouse mode is requested, even while it is not active because the window has no focus.

<a name="ga531689976618ac4d92a075fb634e99dd"></a>
## fplIsWindowResizable()

```c
fpl_common_api bool fplIsWindowResizable ( void )
```

Gets the window resizable state as boolean.

> **Returns:** Returns true when the window is resizable, false otherwise.

<a name="ga2eb0e8f3ef2e649f3c094c9c667f5095"></a>
## fplIsWindowRunning()

```c
fpl_common_api bool fplIsWindowRunning ( void )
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

> **Returns:** Returns true when the position was written, false when the system could not tell it, the platform is not initialized or
> 
> `outX`
> or
> 
> `outY`
> is fpl_null.

<a name="ga66bbb54ac480126587d32450a6593bc1"></a>
## fplSetWindowCursorEnabled()

```c
fpl_common_api void fplSetWindowCursorEnabled ( const bool value)
```

Enables or disables the window cursor.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | The new cursor visibility state. |

<a name="ga54d1760fed11eedaacbd1da68ad6ffd3"></a>
## fplSetWindowDecorated()

```c
fpl_common_api void fplSetWindowDecorated ( const bool value)
```

Enables or disables the window decoration (Titlebar, Border, etc.).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | The new decorated state. |

<a name="ga4e3a1e00084bc326b5a1177b73516d2c"></a>
## fplSetWindowFloating()

```c
fpl_common_api void fplSetWindowFloating ( const bool value)
```

Enables or disables the window floating (Top-most).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | The new floating state. |

<a name="gab3086e9ca9c1bbebb2ef460d44e2ea56"></a>
## fplSetWindowFullscreenRect()

```c
fpl_common_api bool fplSetWindowFullscreenRect ( const bool value, const int32_t x, const int32_t y, const int32_t width, const int32_t height )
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

> **Note:** Fails while the window is hidden, use
> 
> [fplSetWindowState()](#ga8a43a188d25783c3e8956cdf0a8dadce)
> with
> 
> [fplWindowState_Fullscreen](Settings-Configurations#gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48)
> instead.

<a name="ga873459d22dbf4a753d2b81acbc653134"></a>
## fplSetWindowFullscreenSize()

```c
fpl_common_api bool fplSetWindowFullscreenSize ( const bool value, const uint32_t fullscreenWidth, const uint32_t fullscreenHeight, const uint32_t refreshRate )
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

> **Note:** Fails while the window is hidden, use
> 
> [fplSetWindowState()](#ga8a43a188d25783c3e8956cdf0a8dadce)
> with
> 
> [fplWindowState_Fullscreen](Settings-Configurations#gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48)
> instead.

\[X11\] The size and the refresh rate are ignored, the display mode is never changed and the window goes fullscreen in the current display mode.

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

<a name="ga232bf22b21e6d910be36162b53a5ec4e"></a>
## fplSetWindowKeyboardGrab()

```c
fpl_common_api bool fplSetWindowKeyboardGrab ( const bool enabled)
```

Grabs the keyboard, so system shortcuts like Alt+Tab, Super/Win, Alt+Esc, Ctrl+Esc and Alt+F4 go to the window instead of the window manager or the shell.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | enabled | Set to true to grab the keyboard. |

> **Returns:** Returns true when the request was stored, false when it can not be fulfilled on this platform.

> **Note:** Like the mouse grab it is only active while the window has the focus, is shown and is not minimized.

Some key combinations can never be grabbed, for example Ctrl+Alt+Del on Win32 or the virtual terminal switch on X11.

Alt+F4 does not close the window while the keyboard is grabbed, the application gets the keys and needs its own way to end the grab.

> **See also:** [Grabbing the keyboard](Window-style-layout#section_category_window_style_keyboard_grab)

[Capturing keyboard and mouse for a virtual machine](Window-style-layout#section_category_window_style_input_capture)

<a name="ga60f8a5478e2b0b3b0f5c0c64d3f2d11d"></a>
## fplSetWindowMouseGrab()

```c
fpl_common_api bool fplSetWindowMouseGrab ( const bool enabled)
```

Keeps the cursor inside the client area of the window, or lets it move freely again.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | enabled | Set to true to keep the cursor inside the window. |

> **Returns:** Returns true when the request was stored, false when it can not be fulfilled on this platform.

> **Note:** The grab is only active while the window has the focus, is shown and is not minimized. FPL releases it when that ends and restores it when the window gets the focus back, the request stays.

The relative mouse mode (
> 
> [fplSetWindowRelativeMouse()](#ga5583a4d771bcc4c6fa117f093ac5e6d4)
> ) always locks the cursor, regardless of this setting.

When another program holds the mouse, the grab is tried again while the events are pumped, see
> 
> [Grabbing the mouse](Window-style-layout#section_category_window_style_cursor_grab)
> .

> **See also:** [Capturing keyboard and mouse for a virtual machine](Window-style-layout#section_category_window_style_input_capture)

<a name="ga3924b7af5ef9d165edf408a92dbdba80"></a>
## fplSetWindowPosition()

```c
fpl_common_api void fplSetWindowPosition ( const int32_t left, const int32_t top )
```

Changes the window absolute position to the given coordinates.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | left | The left position in screen units. |
| \[in\] | top | The top position in screen units. |

<a name="ga5583a4d771bcc4c6fa117f093ac5e6d4"></a>
## fplSetWindowRelativeMouse()

```c
fpl_common_api bool fplSetWindowRelativeMouse ( const bool enabled)
```

Enables or disables the relative mouse mode: the cursor is hidden and locked, and the move events carry the raw unaccelerated device movement in [fplMouseEvent::deltaX](fplMouseEvent-Struct-Reference#a80faa4b6b562e70a6dc1f5cbeb9bd241) and [fplMouseEvent::deltaY](fplMouseEvent-Struct-Reference#ab5555fcd55d07ec2fe6fa0ead85b607d).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | enabled | Set to true to enable the relative mouse mode. |

> **Returns:** Returns true when the request was stored, false when it can not be fulfilled on this platform.

> **Note:** Like the mouse grab it is only active while the window has the focus, is shown and is not minimized.

While the mode is active, every mouse event carries the position where the mode started in
> 
> [fplMouseEvent::mouseX](fplMouseEvent-Struct-Reference#a4113a1a9a06a493f562e9b5e596ef2f2)
> and
> 
> [fplMouseEvent::mouseY](fplMouseEvent-Struct-Reference#a9643b20df47c44c02ad1dd10fbafc5ec)
> .
> 
> [fplWarpWindowCursor()](#gad5bc6cc73de5cb8de249627e1a048b77)
> moves that position instead of the hidden cursor.

When the relative mode ends, the cursor appears again at that position.

\[X11\] The raw movement needs XInput2 (libXi). Without it, or with FPL_NO_X11_XINPUT2, FPL warps the cursor back to the window center and the deltas are accelerated like the cursor.

> **See also:** [Relative mouse mode](Window-style-layout#section_category_window_style_cursor_relative)

[Capturing keyboard and mouse for a virtual machine](Window-style-layout#section_category_window_style_input_capture)

<a name="ga674e4a092f00bafbd14d69d161f16d72"></a>
## fplSetWindowResizeable()

```c
fpl_common_api void fplSetWindowResizeable ( const bool value)
```

Enables or disables the ability to resize the window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | The new resizable state. |

<a name="ga8feece36ac0a26f6aed88eda46ad7781"></a>
## fplSetWindowSize()

```c
fpl_common_api void fplSetWindowSize ( const uint32_t width, const uint32_t height )
```

Resizes the window to fit the inner size based on the given size.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | width | The width in screen units. |
| \[in\] | height | The height in screen units. |

<a name="ga8a43a188d25783c3e8956cdf0a8dadce"></a>
## fplSetWindowState()

```c
fpl_common_api bool fplSetWindowState ( const fplWindowState newState)
```

Changes the current window state.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | newState | The new window state. |

> **Returns:** Returns true when the window state was changed, false otherwise.

> **Note:** A hidden window only remembers the new state, it is applied when the window is shown with
> 
> [fplSetWindowVisibility()](#ga9f395bf1464136b7d92fed4ef3ca6661)
> .

<a name="ga0324cd21d18f99d845ffc930bb0bb6be"></a>
## fplSetWindowTitle()

```c
fpl_common_api void fplSetWindowTitle ( const char * title)
```

Changes the window title to the given string.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | title | The title string. |

<a name="ga9f395bf1464136b7d92fed4ef3ca6661"></a>
## fplSetWindowVisibility()

```c
fpl_common_api bool fplSetWindowVisibility ( const fplWindowVisibilityState newVisibility)
```

Shows or hides the window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | newVisibility | The new visibility. |

> **Returns:** Returns true when the window has the new visibility, false otherwise.

> **Note:** A hidden window keeps its state and its video context. It is not managed by the window manager and has no taskbar entry. Showing it applies the state it had or was given while it was hidden.

Showing a hidden window brings it to the foreground and gives it the focus, the system may refuse that (see
> 
> [fplWindowSettings::isFocusedOnStart](fplWindowSettings-Struct-Reference#ad3cc7f802ae9f22e93b94b3d87ae6824)
> ). The first show of a window that started hidden is its start: it takes the focus only when
> 
> [fplWindowSettings::isFocusedOnStart](fplWindowSettings-Struct-Reference#ad3cc7f802ae9f22e93b94b3d87ae6824)
> is set and it is not shown minimized. \[X11\] A window shown minimized never takes the focus.

Pushes a
> 
> [fplWindowEventType_Shown](Window-events#gga0d4a534f85008142221408df6d0f7ffea5660db4a824736946bdd4f25803fbd9c)
> or
> 
> [fplWindowEventType_Hidden](Window-events#gga0d4a534f85008142221408df6d0f7ffea9b44520de926c0408d31acb209ee1d2f)
> event when the visibility changes.

<a name="gad5bc6cc73de5cb8de249627e1a048b77"></a>
## fplWarpWindowCursor()

```c
fpl_platform_api bool fplWarpWindowCursor ( const int32_t x, const int32_t y )
```

Moves the cursor to a position in window coordinates, the same coordinates the mouse events use.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | x | The horizontal position in the client area, starting at the left edge. |
| \[in\] | y | The vertical position in the client area, starting at the top edge. |

> **Returns:** Returns true when the cursor was moved, false when there is no visible window.

> **Note:** The move event that follows the warp has a delta of zero, so the warp itself never shows up as movement.

Positions outside of the client area are allowed. While the mouse is grabbed (
> 
> [fplSetWindowMouseGrab()](#ga60f8a5478e2b0b3b0f5c0c64d3f2d11d)
> ), the target is limited to the client area.

In the relative mouse mode (
> 
> [fplSetWindowRelativeMouse()](#ga5583a4d771bcc4c6fa117f093ac5e6d4)
> ) the hidden cursor stays where it is, the warp moves the position the mouse events carry and where the cursor appears when the mode ends.

> **See also:** [Moving the cursor](Window-style-layout#section_category_window_style_cursor_warp)

<a name="ga34a1b00f8242ccf7359f7037353aecc6"></a>
## fplWindowUpdate()

```c
fpl_platform_api bool fplWindowUpdate ( void )
```

Clears the internal event queue and updates input devices if needed.

> **Returns:** Returns true when the window is still active, false otherwise.
