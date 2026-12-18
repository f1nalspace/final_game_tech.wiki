### Table of Contents

- [Reading/Setting the style](#section_category_window_style_style)
  - [Decoration (Border, Titlebar)](#subsection_category_window_style_style_decorated)
  - [Floating (Always on top)](#subsection_category_window_style_floating)
  - [Resizeable](#subsection_category_window_style_resizable)
- [Getting/Changing the size/position](#section_category_window_style_size)
  - [Window position](#subsection_category_window_style_size_pos)
  - [Window size](#subsection_category_window_style_size_window)
  - [Fullscreen size](#subsection_category_window_style_size_fullscreen)
- [Changing the window cursor](#section_category_window_style_cursor)
- [Moving the cursor](#section_category_window_style_cursor_warp)
- [Grabbing the mouse](#section_category_window_style_cursor_grab)
- [Relative mouse mode](#section_category_window_style_cursor_relative)
- [Grabbing the keyboard](#section_category_window_style_keyboard_grab)
- [Capturing keyboard and mouse for a virtual machine](#section_category_window_style_input_capture)
- [Get/Set the window title](#section_category_window_style_title)
- [Get/Set the window state](#section_category_window_style_state)
- [Reading/Writing the clipboard](#section_category_window_style_clipboard)
- [Querying displays/monitors](#section_category_window_style_displays)
  - [Enumerating displays](#subsection_category_window_style_displays_enumerate)
  - [Querying a specific display](#subsection_category_window_style_displays_specific)
  - [Querying display modes](#subsection_category_window_style_displays_modes)
  - [Querying the current display mode](#subsection_category_window_style_displays_current_mode)
- [Notes](#section_category_window_style_notes)

# <a name="section_category_window_style_style"></a> Reading/Setting the style

## <a name="subsection_category_window_style_style_decorated"></a> Decoration (Border, Titlebar)

By default, a window is decorated. This means that it has a border, a title bar, and can be moved by the user.

If you enable window decorations, your window will have a border and a title bar always.

Use [fplIsWindowDecorated()](Window-functions#gab6c84ffdfc7706c0cc62307ac5cdd198) to determine if the window has decoration enabled or not.

Use [fplSetWindowDecorated()](Window-functions#ga54d1760fed11eedaacbd1da68ad6ffd3) to enable/disable the window decoration.

**Example:**

```c
// Enable window decoration
(true);

// Disable window decoration
(false);

// Toggle window decoration
(!());
```

> **Note:** You can overwrite the default decoration behavior by changing the value in
> 
> [fplWindowSettings::isDecorated](fplWindowSettings-Struct-Reference#af6764f6405057c0abf4d3f23f726d2d4)
> from the
> 
> [fplSettings::window](fplSettings-Struct-Reference#a1fb7180bd7fc7671451233c467db4a42)
> field at startup.

## <a name="subsection_category_window_style_floating"></a> Floating (Always on top)

By default, a window is not in floating mode. This means when another window gets focus, your window loses its focus.

If you set your window to floating instead, your window will always be on top of others.

Use [fplIsWindowFloating()](Window-functions#ga457196f737ead750544c32cadfc6b81f) to determine if the window is floating or not.

Use [fplSetWindowFloating()](Window-functions#ga4e3a1e00084bc326b5a1177b73516d2c) to enable/disable the window floating.

**Example:**

```c
// Enable window floating
(true);

// Disable window floating
(false);

// Toggle window floating
(!());
```

> **Note:** You can overwrite the default floating behavior by changing the value in
> 
> [fplWindowSettings::isFloating](fplWindowSettings-Struct-Reference#a0b553d08b4d56b73082cdc8a7f6ef00c)
> from the
> 
> [fplSettings::window](fplSettings-Struct-Reference#a1fb7180bd7fc7671451233c467db4a42)
> field at startup.

## <a name="subsection_category_window_style_resizable"></a> Resizeable

By default, a window is resizeable. This means you can resize your window however you like.

Use [fplIsWindowResizable()](Window-functions#ga531689976618ac4d92a075fb634e99dd) to determine if the window is resizable or not.

Use [fplSetWindowResizeable()](Window-functions#ga674e4a092f00bafbd14d69d161f16d72) to enable/disable the window resizing.

**Example:**

```c
// Enable resizing of the window
(true);

// Disable resizing of the window
(false);

// Toggle window resizing mode
(!());
```

> **Note:** You can overwrite the default resizable behavior by changing the value in
> 
> [fplWindowSettings::isResizable](fplWindowSettings-Struct-Reference#a82b5f9da0b97fe3ee862a4e7cf1741b0)
> from the
> 
> [fplSettings::window](fplSettings-Struct-Reference#a1fb7180bd7fc7671451233c467db4a42)
> field at startup.

# <a name="section_category_window_style_size"></a> Getting/Changing the size/position

## <a name="subsection_category_window_style_size_pos"></a> Window position

By default, a window uses either the default position from the platform or a fixed location of 0x0 screen units.

Use [fplSetWindowPosition()](Window-functions#ga3924b7af5ef9d165edf408a92dbdba80) to change the position of the window Use [fplGetWindowPosition()](Window-functions#gac6fe78abd4453e7649cf6c6cdde088f3) to retrieve the current absolute window position from the top-left corner

**Example:**

```c
// Retrieve absolute window position
 curPos;
if ((&curPos)) {
    // Do something with the window position
}

// Change window absolute position to 0x0
(0, 0);
```

## <a name="subsection_category_window_style_size_window"></a> Window size

By default, a window is created using either the default size of the platform or a fixed size of 400x400 screen units.

Use [fplSetWindowSize()](Window-functions#ga8feece36ac0a26f6aed88eda46ad7781) to change the size of the area of the window.

Use [fplGetWindowSize()](Window-functions#ga94dce1f8388b1b69de23453b6e2f85d8) to get the size of the area of the window.

**Example:**

```c
// Retrieve window inner/client size
 curSize;
if ((&curSize)) {
    // Do something with the client size
}

// Change window size to fit 800x600 screen units inside the client area
(800, 600);
```

> **Note:** You can overwrite the default window size by changing the value in
> 
> [fplWindowSettings::windowSize](fplWindowSettings-Struct-Reference#a10b54a60926eb8bca251d56a36a6792e)
> from the
> 
> [fplSettings::window](fplSettings-Struct-Reference#a1fb7180bd7fc7671451233c467db4a42)
> field at startup.

Changing the window size changes the total size of the window - when decorations are enabled.

## <a name="subsection_category_window_style_size_fullscreen"></a> Fullscreen size

By default, the window is created in non-fullscreen mode, using [fplWindowSettings::windowSize](fplWindowSettings-Struct-Reference#a10b54a60926eb8bca251d56a36a6792e) from the [fplSettings::window](fplSettings-Struct-Reference#a1fb7180bd7fc7671451233c467db4a42) or the default window size. See [Window size](#subsection_category_window_style_size_window) for more details.

Use [fplSetWindowFullscreenSize()](Window-functions#ga873459d22dbf4a753d2b81acbc653134) to enable/disable fullscreen for the window with a given **size** and a **color depth** with support of switching the screen-resolution if needed.

Use [fplSetWindowFullscreenRect()](Window-functions#gab3086e9ca9c1bbebb2ef460d44e2ea56) to enable/disable fullscreen for the window with a given **size** and a **position** without changing the screen-resolution.

Use [fplIsWindowFullscreen()](Window-functions#ga7a72d292c49b355bc065c67ec6fd1c25) to determine if the window is in fullscreen mode or not.

**Enable fullscreen example:**

```c
// Enable fullscreen on the nearest desktop
();

// or

// Enable fullscreen on the nearest desktop
(true, 0, 0, 0);

// Enable 1080p fullscreen on the nearest desktop
(true, 1920, 1080, 0);

// Switch to 1080p screen resolution with a refresh rate of 60 Hz on the nearest desktop
(true, 1920, 1080, 60);

// Enable a 4k stretched resolution on two 1080p monitor left-right configuration
(true, 0, 0, 3840, 1080);
```

**Disable fullscreen example:**

```c
// Disable fullscreen size
(false, 0, 0, 0);

// or

// Disable fullscreen rect
(false, 0, 0, 0, 0);

// or

// Disable fullscreen
();
```

**Query fullscreen state:**

```c
if (()) {
    // Do something on fullscreen mode
}

// Toggle fullscreen
(!fplIsWindowFullScreen(), 0, 0, 0);
```

> **Note:** Set
> 
> [fplWindowSettings::isFullscreen](fplWindowSettings-Struct-Reference#ab1eb7c23265c43ef5f4ad627f96bb123)
> to true to enable fullscreen at startup.

You can overwrite the fullscreen window size by changing the value in
> 
> [fplWindowSettings::fullscreenSize](fplWindowSettings-Struct-Reference#a51ae66287792e305c09d9726b988d8e5)
> from the
> 
> [fplSettings::window](fplSettings-Struct-Reference#a1fb7180bd7fc7671451233c467db4a42)
> field at startup.

You can overwrite the fullscreen refresh rate by changing the value in
> 
> [fplWindowSettings::fullscreenRefreshRate](fplWindowSettings-Struct-Reference#ad35c569401be12db950d6a75e6647ca9)
> from the
> 
> [fplSettings::window](fplSettings-Struct-Reference#a1fb7180bd7fc7671451233c467db4a42)
> field at startup.

If width or height in the
> 
> [fplWindowSettings.fullscreenSize](fplWindowSettings-Struct-Reference#a51ae66287792e305c09d9726b988d8e5)
> field is zero, the current desktop rectangle is used from the nearest display.

\[X11\] The display resolution and the refresh rate cannot be changed, the size and the refresh rate are ignored and the window goes fullscreen in the current display mode.

# <a name="section_category_window_style_cursor"></a> Changing the window cursor

By default, the window has cursors enabled. Use [fplSetWindowCursorEnabled](Window-functions#ga66bbb54ac480126587d32450a6593bc1) to show/hide the cursor.

**Example:**

```c
// Enable the cursor
(true);

// Disable the cursor
(false);
```

# <a name="section_category_window_style_cursor_warp"></a> Moving the cursor

Use [fplWarpWindowCursor()](Window-functions#gad5bc6cc73de5cb8de249627e1a048b77) to move the cursor to a position in window coordinates, the same coordinates the mouse events use.

The move event that follows the warp has a delta of zero, so the warp itself never shows up as movement.

**Example:**

```c
// Move the cursor to the center of the window
 windowSize;
if ((&windowSize)) {
    (windowSize. / 2, windowSize. / 2);
}
```

> **Note:** While the mouse is grabbed (
> 
> [Grabbing the mouse](#section_category_window_style_cursor_grab)
> ), the target is limited to the client area, like the cursor itself.

In the relative mouse mode (
> 
> [Relative mouse mode](#section_category_window_style_cursor_relative)
> ), the warp moves the position the mouse events carry and where the cursor appears when the mode ends, the hidden cursor stays where it is.

# <a name="section_category_window_style_cursor_grab"></a> Grabbing the mouse

Use [fplSetWindowMouseGrab()](Window-functions#ga60f8a5478e2b0b3b0f5c0c64d3f2d11d) to keep the cursor inside the client area of the window, for example for a game or a virtual machine display.

The cursor stays visible, only its movement ends at the edges of the client area. The cage follows the window when it is moved, resized or switches to fullscreen.

**Example:**

```c
// Keep the cursor inside the window
(true);

// Let it move freely again
(false);

// The requested state, also while the grab is not active
bool isGrabbed = ();
```

> **Note:** The grab is only active while the window has the focus, is shown and is not minimized. FPL releases it when that ends and restores it when the window gets the focus back, the request itself stays. An application that wants to end the grab on focus loss calls fplSetWindowMouseGrab(false) on
> 
> [fplWindowEventType_LostFocus](Window-events#gga0d4a534f85008142221408df6d0f7ffea35d91fb1669de46ac92f83b71b7061a1)
> .

When another program holds the mouse (X11: the window manager right after Alt+Tab), the grab can not be applied at once. FPL tries again while the events are pumped (
> 
> [fplWindowUpdate()](Window-functions#ga34a1b00f8242ccf7359f7037353aecc6)
> ,
> 
> [fplPollEvent()](Window-events#ga108ef32f7257fb7f7def9104e14a30d7)
> ,
> 
> [fplPollEvents()](Window-events#gab963a771d8b9c886d6a9ca79fe25b029)
> ), so the grab becomes active a moment later.

\[Win32\] While the window is moved or resized with the mouse, while a menu is open and after a click that activated the window, the cursor is not grabbed until the mouse buttons are released. Other programs can reset the cursor clip rectangle, FPL applies it again every few seconds.

\[X11\] A grabbed mouse belongs to the application for the whole desktop. When a debugger stops the application while the mouse is grabbed, the mouse can not leave the window until the application continues or ends.

For a hidden cursor that reports raw movement instead of stopping at the edges, use the relative mouse mode (
> 
> [Relative mouse mode](#section_category_window_style_cursor_relative)
> ). To move the cursor yourself, see
> 
> [Moving the cursor](#section_category_window_style_cursor_warp)
> .

# <a name="section_category_window_style_cursor_relative"></a> Relative mouse mode

Use [fplSetWindowRelativeMouse()](Window-functions#ga5583a4d771bcc4c6fa117f093ac5e6d4) for a camera in a game or a virtual machine with a relative mouse. The cursor is hidden and locked, and the move events carry the raw movement of the device in [fplMouseEvent::deltaX](fplMouseEvent-Struct-Reference#a80faa4b6b562e70a6dc1f5cbeb9bd241) and [fplMouseEvent::deltaY](fplMouseEvent-Struct-Reference#ab5555fcd55d07ec2fe6fa0ead85b607d), without the acceleration of the operating system and without ever ending at an edge.

All mouse events carry the position where the mode started in [fplMouseEvent::mouseX](fplMouseEvent-Struct-Reference#a4113a1a9a06a493f562e9b5e596ef2f2) and [fplMouseEvent::mouseY](fplMouseEvent-Struct-Reference#a9643b20df47c44c02ad1dd10fbafc5ec). When the mode ends, the cursor appears again at that position.

**Example:**

```c
(true);

 ev;
while ((&ev)) {
    if (ev. ==  && ev.mouse. == ) {
        cameraYaw += ev.mouse.deltaX * mouseSensitivity;
        cameraPitch += ev.mouse.deltaY * mouseSensitivity;
    }
}

(false);
```

> **Note:** The relative mode wins over the mouse grab (
> 
> [Grabbing the mouse](#section_category_window_style_cursor_grab)
> ): while it is active, the cursor is locked regardless of
> 
> [fplSetWindowMouseGrab()](Window-functions#ga60f8a5478e2b0b3b0f5c0c64d3f2d11d)
> . When it ends, the mouse grab applies again.

Like the mouse grab it is only active while the window has the focus, is shown and is not minimized, FPL ends and restores it by itself.

[fplWarpWindowCursor()](Window-functions#gad5bc6cc73de5cb8de249627e1a048b77)
> does not move the hidden cursor in the relative mode, it moves the position the events carry and where the cursor appears afterwards.

Devices that report absolute positions (remote desktop, virtual machine tablets, graphics tablets) are turned into movement in screen pixels.

\[Win32\] The movement comes from raw input (WM_INPUT). While the mode is active, the application must not register the mouse for raw input itself.

\[X11\] The movement comes from the raw events of XInput2 (libXi, loaded at runtime). Without it, or when FPL_NO_X11_XINPUT2 is defined, FPL warps the cursor back to the window center after every motion, and the deltas are accelerated like the cursor. Builds with FPL_NO_RUNTIME_LINKING link libXi then (-lXi), unless FPL_NO_X11_XINPUT2 is defined.

All other mouse events work as described in
> 
> [Mouse events](Window-events-2#subsection_category_window_events_handle_event_type_mouse)
> . How the relative mode and the keyboard grab work together for a virtual machine display is shown in
> 
> [Capturing keyboard and mouse for a virtual machine](#section_category_window_style_input_capture)
> .

# <a name="section_category_window_style_keyboard_grab"></a> Grabbing the keyboard

Use [fplSetWindowKeyboardGrab()](Window-functions#ga232bf22b21e6d910be36162b53a5ec4e) so that system shortcuts like Alt+Tab, Super/Win, Alt+Esc, Ctrl+Esc and Alt+F4 go to the window instead of the window manager or the shell, for example for a virtual machine display.

All other keys and the text input work as before.

**Example:**

```c
// Grab the keyboard and the mouse, like a virtual machine does after a click into its display
(true);
(true);

// Ctrl+Alt+G gives both back, the keys reach the application because the keyboard is grabbed
if (ev. ==  && ev.keyboard. ==  && ev.keyboard.buttonState == ) {
    bool isCtrlDown = (ev.keyboard.modifiers & ( | )) != 0;
    bool isAltDown = (ev.keyboard.modifiers & ( | )) != 0;
    if (isCtrlDown && isAltDown && ev.keyboard.mappedKey == ) {
        (false);
        (false);
    }
}
```

> **Note:** Like the mouse grab it is only active while the window has the focus, is shown and is not minimized, FPL ends and restores it by itself.

Alt+F4 does not close the window while the keyboard is grabbed. The application gets the keys and needs its own way to end the grab or to quit.

\[X11\] FPL grabs the keyboard with XGrabKeyboard(). What the X server does itself before any client sees the keys can not be grabbed: the virtual terminal switch (Ctrl+Alt+F1..F12), Ctrl+Alt+Backspace when it is enabled, and Magic SysRq.

\[X11\] A grabbed keyboard belongs to the application for the whole desktop. When a debugger stops the application while the keyboard is grabbed, no other window gets keys until the application continues or ends. Switch to a virtual terminal to end it then.

\[Win32\] FPL installs a low level keyboard hook (WH_KEYBOARD_LL) that takes Win, Alt, Ctrl, Tab, Esc and Print away from the system and reports them itself, so they stay in order with the other keys. Ctrl+Alt+Del and Win+L can never be grabbed.

\[Win32\] Windows removes a low level hook that takes longer than the LowLevelHooksTimeout of the system, and it delays every key of the desktop until then. The hook runs while the application pumps its events, so pump them often (at least every 100 ms). FPL installs a lost hook again, as soon as it notices.

\[Win32\] While the keyboard is grabbed, Alt, F10 and Alt+Space do not open the window menus.

The keys themselves come as keyboard events (
> 
> [Keyboard events](Window-events-2#subsection_category_window_events_handle_event_type_keyboard)
> ), with the physical key in
> 
> [fplKeyboardEvent::scanCode](fplKeyboardEvent-Struct-Reference#a851b6e96e66b48eceb89405ba3efd01f)
> . How it all works together for a virtual machine display is shown in
> 
> [Capturing keyboard and mouse for a virtual machine](#section_category_window_style_input_capture)
> .

# <a name="section_category_window_style_input_capture"></a> Capturing keyboard and mouse for a virtual machine

A virtual machine display (like the SDL or GTK display of qemu) puts everything above together: after a hotkey or a click into the display, it grabs the keyboard, switches to the relative mouse mode and passes the raw movement and the physical keys on to the guest. The same hotkey gives both back.

While it is not captured, a guest with an absolute pointing device (a tablet) gets the cursor position, and the keyboard follows the cursor: it is grabbed while the cursor is over the display, like "grab on hover".

The demo FPL_InputGrab in the repository does the same with its own hotkeys and logs every event.

**Example:**

```c
// The virtual machine side, not part of FPL
void GuestKey(uint32_t scanCode, bool isDown);
void GuestRelativeMove(int32_t deltaX, int32_t deltaY);
void GuestAbsolutePosition(int32_t x, int32_t y);
void GuestButton( button, bool isDown);
void GuestWheel(float verticalDelta, float horizontalDelta);

static void ApplyCapture(const bool isCaptured, const bool isCursorInside) {
    bool isKeyboardGrabbed = isCaptured || isCursorInside;
    (isKeyboardGrabbed);
    (isCaptured);
}

bool isCaptured = false;
bool isCursorInside = false;
while (()) {
     ev;
    while ((&ev)) {
        if (ev. ==  && ev.keyboard. == ) {
            bool isCtrlDown = (ev.keyboard.modifiers & ( | )) != 0;
            bool isAltDown = (ev.keyboard.modifiers & ( | )) != 0;
            bool isHotkey = isCtrlDown && isAltDown && ev.keyboard.mappedKey == ;
            if (isHotkey) {
                // Ctrl+Alt+G captures and gives back, the hotkey itself never reaches the guest
                if (ev.keyboard.buttonState == ) {
                    isCaptured = !isCaptured;
                    ApplyCapture(isCaptured, isCursorInside);
                }
            } else {
                // The physical key, the guest applies its own keyboard layout. A repeat is a press again.
                bool isDown = ev.keyboard.buttonState >= ;
                GuestKey(ev.keyboard.scanCode, isDown);
            }
        } else if (ev. == ) {
            switch (ev.mouse.) {
                case :
                {
                    if (isCaptured) {
                        GuestRelativeMove(ev.mouse.deltaX, ev.mouse.deltaY);
                    } else {
                        GuestAbsolutePosition(ev.mouse.mouseX, ev.mouse.mouseY);
                    }
                } break;

                case :
                {
                    bool isDown = ev.mouse.buttonState >= ;
                    GuestButton(ev.mouse.mouseButton, isDown);
                } break;

                case :
                {
                    GuestWheel(ev.mouse.wheelDelta, 0.0f);
                } break;

                case :
                {
                    GuestWheel(0.0f, ev.mouse.wheelDelta);
                } break;

                case :
                case :
                {
                    isCursorInside = ev.mouse. == ;
                    ApplyCapture(isCaptured, isCursorInside);
                } break;

                default:
                    break;
            }
        }
    }

    // ... Draw the display of the guest
}
```

> **Note:** Losing the focus suspends the grabs and releases every key and mouse button that is still held, so the guest gets a release for each of them and no key stays pressed. When the focus comes back, FPL restores the grabs by itself. A display that ends the capture on focus loss, like the SDL display of qemu, sets isCaptured to false and calls ApplyCapture() on
> 
> [fplWindowEventType_LostFocus](Window-events#gga0d4a534f85008142221408df6d0f7ffea35d91fb1669de46ac92f83b71b7061a1)
> .

The scan code is PC scan code set 1, which a PC guest takes as it is. Other key codes, like Linux evdev codes or USB HID usages, are made from it with a table. Keys without a scan code report zero and are best left out.

When the guest moves its own cursor while it has an absolute pointing device,
> 
> [fplWarpWindowCursor()](Window-functions#gad5bc6cc73de5cb8de249627e1a048b77)
> puts the host cursor there. The move event that follows has a delta of zero and the position the guest already knows.

While the relative mouse mode holds the cursor, there are no enter and leave events. The only one is the enter when the mode pulls the cursor into the window, see
> 
> [Mouse events](Window-events-2#subsection_category_window_events_handle_event_type_mouse)
> .

A guest with only a relative mouse (PS/2) gets no mouse input until it is captured, usually a click into the display captures it then.

# <a name="section_category_window_style_title"></a> Get/Set the window title

By default, the window has an unnamed title. Use [fplSetWindowTitle](Window-functions#ga0324cd21d18f99d845ffc930bb0bb6be) to set a window title on runtime.

**Example:**

```c
// Set window title
("My awesome application");

// Get the window title
char titleBuffer[];
(titleBuffer, (titleBuffer));
```

> **Note:** You can overwrite the window title by changing the value in
> 
> [fplWindowSettings::title](fplWindowSettings-Struct-Reference#ada2f1dfa3887d4088b95ee3636a0045b)
> from the
> 
> [fplSettings::window](fplSettings-Struct-Reference#a1fb7180bd7fc7671451233c467db4a42)
> field at startup.

# <a name="section_category_window_style_state"></a> Get/Set the window state

By default, the window has a normal default state.

- Use [fplSetWindowState](Window-functions#ga8a43a188d25783c3e8956cdf0a8dadce) to change to state the window state to a different one.
- Use [fplGetWindowState](Window-functions#ga6929ccb28820aed9bd6dfc2ea236e899) to retrieve the current state of the window

**Example:**

```c
// Iconify the window
();

// Maximize the window
();

// Reset to the normal when not normal
 curState = ();
if (curState != ) {
    ();
}
```

> **Note:** When the window is in fullscreen mode,
> 
> [fplWindowState_Fullscreen](Settings-Configurations#gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48)
> is returned from
> 
> [fplGetWindowState()](Window-functions#ga6929ccb28820aed9bd6dfc2ea236e899)
> always.

> **Warning:** The window state
> 
> [fplWindowState_Fullscreen](Settings-Configurations#gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48)
> can never be set.

# <a name="section_category_window_style_clipboard"></a> Reading/Writing the clipboard

FPL can read and write the system clipboard text.

- Use [fplClipboardGetText()](Clipboard-functions#ga674da380c99eb5fa94a4b97dfcaa2318) to read the current clipboard text into a destination buffer.
- Use [fplClipboardSetText()](Clipboard-functions#ga79792ed5baaecc432c56c9648b8ecaae) to overwrite the clipboard text with a new string.
- Use [fplClipboardSetTextLen()](Clipboard-functions#gabf756d30dafdefc8aa59b1151792c54c) to overwrite the clipboard text with a string of a given length.

The clipboard has no size limit, so the text is read in two steps - ask for the required size first and read it with a buffer of that size afterwards.

```c
// Write text into the clipboard
("Copied from FPL");

// Read text from the clipboard
size_t requiredLength = (, 0);
if (requiredLength > 0) {
    size_t bufferSize = requiredLength + 1;
    char *clipboard = (char *)(bufferSize);
    if ((clipboard, bufferSize) > 0) {
        ("Clipboard: %s\n", clipboard);
    }
    (clipboard);
}
```

> **Note:** [fplClipboardGetText()](Clipboard-functions#ga674da380c99eb5fa94a4b97dfcaa2318)
> returns zero when the clipboard does not contain any text, when the destination buffer is too small or when the transfer failed.

# <a name="section_category_window_style_displays"></a> Querying displays/monitors

FPL can enumerate the connected displays and query their properties through the [fplDisplayInfo](fplDisplayInfo-Struct-Reference) and [fplDisplayMode](fplDisplayMode-Struct-Reference) structures.

## <a name="subsection_category_window_style_displays_enumerate"></a> Enumerating displays

Use [fplGetDisplayCount()](Display-Monitor-functions#gaaf6c5b8b17fc8d472d0e829771ed60f9) to get the number of active displays, and [fplGetDisplays()](Display-Monitor-functions#ga0db7b2413a3e46e91cc61f9cad8be7fd) to fill an array of [fplDisplayInfo](fplDisplayInfo-Struct-Reference) structures.

```c
 displays[8];
size_t displayCount = (displays, (displays));
for (size_t i = 0; i < displayCount; ++i) {
    ("Display '%s' %dx%d%s\n",
        displays[i].id,
        displays[i].physicalSize.width, displays[i].physicalSize.height,
        displays[i].isPrimary ? " (primary)" : "");
}
```

## <a name="subsection_category_window_style_displays_specific"></a> Querying a specific display

FPL provides several functions to retrieve a single [display info](fplDisplayInfo-Struct-Reference):

- [fplGetPrimaryDisplay()](Display-Monitor-functions#gabcb880f3decf56c2827973065fe7e06a) gets the primary display.
- [fplGetWindowDisplay()](Display-Monitor-functions#ga35c473ca4b41a703233a8014a9259b2d) gets the display the FPL window is currently on.
- [fplGetDisplayFromPosition()](Display-Monitor-functions#ga0118b8774700017406cd6eaf4a9c143c) gets the display that contains a given screen coordinate.

```c
 info;

// Get the display the window currently lives on
if ((&info)) {
    ("Window is on display '%s'\n", info.);
}
```

## <a name="subsection_category_window_style_displays_modes"></a> Querying display modes

Use [fplGetDisplayModes()](Display-Monitor-functions#ga279945ab7ec239f48eed3a4673ce8cb6) to retrieve the supported [fplDisplayMode](fplDisplayMode-Struct-Reference) entries (size, color depth, refresh rate) for a display id.

A mode has its refresh rate twice: [fplDisplayMode::refreshRate](fplDisplayMode-Struct-Reference#ad18bfd87a2bc9f90473759b717772013) in whole Hz as the platform reports it, and [fplDisplayMode::refreshRateMillihertz](fplDisplayMode-Struct-Reference#a70ca911679432b0e43a002344a984b24) exact in millihertz (143.995 Hz is 143995).

```c
 primary;
if ((&primary)) {
     modes[64];
    size_t modeCount = (primary., modes, (modes));
    for (size_t i = 0; i < modeCount; ++i) {
        ("%dx%d @ %d Hz (%d mHz), %d bpp\n",
            modes[i].width, modes[i].height,
            modes[i].refreshRate, modes[i].refreshRateMillihertz, modes[i].colorBits);
    }
}
```

## <a name="subsection_category_window_style_displays_current_mode"></a> Querying the current display mode

Use [fplGetCurrentDisplayMode()](Display-Monitor-functions#ga26e95313061f01084363e126116946f2) to get the mode that is active right now on a display, for example to match the refresh rate of the monitor.

```c
 primary;
 currentMode;
if ((&primary) && (primary., &currentMode)) {
    ("%dx%d @ %d.%03d Hz\n",
        currentMode., currentMode.,
        currentMode. / 1000, currentMode. % 1000);
}
```

> **Note:** \[Win32\] The mode list only knows whole Hz, refreshRateMillihertz is refreshRate \* 1000 there. The current mode has the exact rate from QueryDisplayConfig() (Windows 7 or higher), its refreshRate stays the whole Hz of Windows (59 for 59.94 Hz), so the mode is found in the list.

\[X11\] Under XWayland the RandR modes are made up from the current Wayland mode, all with roughly its rate. FPL reads the modes and the current mode of the connector with the same name from the kernel then (DRM/KMS, libdrm loaded at runtime, the user needs access to /dev/dri/card\*). Without libdrm, without that access or when FPL_NO_X11_DRM is defined the made-up RandR modes are returned. Builds with FPL_NO_RUNTIME_LINKING link libdrm (-ldrm), unless FPL_NO_X11_DRM is defined.

# <a name="section_category_window_style_notes"></a> Notes

> **Note:** Use
> 
> [fplSetDefaultWindowSettings()](Settings-Configurations#gaf25bec09ab291fed01f325ad04f33a75)
> to initialize a
> 
> [fplWindowSettings](fplWindowSettings-Struct-Reference)
> to a default state.
