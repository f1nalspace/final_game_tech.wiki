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
- [Get/Set the window title](#section_category_window_style_title)
- [Get/Set the window state](#section_category_window_style_state)
- [Reading/Writing the clipboard](#section_category_window_style_clipboard)
- [Querying displays/monitors](#section_category_window_style_displays)
  - [Enumerating displays](#subsection_category_window_style_displays_enumerate)
  - [Querying a specific display](#subsection_category_window_style_displays_specific)
  - [Querying display modes](#subsection_category_window_style_displays_modes)
- [Notes](#section_category_window_style_notes)

# <a name="section_category_window_style_style"></a> Reading/Setting the style

## <a name="subsection_category_window_style_style_decorated"></a> Decoration (Border, Titlebar)

By default, a window is decorated. This means that it has a border, a title bar, and can be moved by the user.

If you enable window decorations, your window will have a border and a title bar always.

Use [fplIsWindowDecorated()](Window-functions#ga298318208aacc46eb58eb4fef0879f29) to determine if the window has decoration enabled or not.

Use [fplSetWindowDecorated()](Window-functions#ga396ce33c4134eb80ec04bc3123c75566) to enable/disable the window decoration.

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

Use [fplIsWindowFloating()](Window-functions#ga2b1ad4e0024377cbcaeb774913083fb5) to determine if the window is floating or not.

Use [fplSetWindowFloating()](Window-functions#ga19df5c7d964a513e4ff52dcdd893a2a3) to enable/disable the window floating.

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

Use [fplIsWindowResizable()](Window-functions#ga5b0b4916968cd58b543b01efcc473256) to determine if the window is resizable or not.

Use [fplSetWindowResizeable()](Window-functions#ga3bad16c29203891c73407a99d2b75310) to enable/disable the window resizing.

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

Use [fplSetWindowPosition()](Window-functions#ga60bf027f9703abfd35d9956232e815f8) to change the position of the window Use [fplGetWindowPosition()](Window-functions#ga1961b2f4baf8580f48894a496ea3a41f) to retrieve the current absolute window position from the top-left corner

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

Use [fplSetWindowSize()](Window-functions#gab09d97edc9af2f681d7520923ccc3513) to change the size of the area of the window.

Use [fplGetWindowSize()](Window-functions#ga78b0699f68b5467c4d73531f7dac5474) to get the size of the area of the window.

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

Use [fplSetWindowFullscreenSize()](Window-functions#ga8407f8d99693a530cc048d7f78bda811) to enable/disable fullscreen for the window with a given **size** and a **color depth** with support of switching the screen-resolution if needed.

Use [fplSetWindowFullscreenRect()](Window-functions#ga1c13dc0085def72d17749128ef7307fa) to enable/disable fullscreen for the window with a given **size** and a **position** without changing the screen-resolution.

Use [fplIsWindowFullscreen()](Window-functions#gaf3f31d732c775978eaab0cf802ce2ab6) to determine if the window is in fullscreen mode or not.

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

# <a name="section_category_window_style_cursor"></a> Changing the window cursor

By default, the window has cursors enabled. Use [fplSetWindowCursorEnabled](Window-functions#gac2d4811292d900c6cb3f6b56e78bb6ba) to show/hide the cursor.

**Example:**

```c
// Enable the cursor
(true);

// Disable the cursor
(false);
```

# <a name="section_category_window_style_title"></a> Get/Set the window title

By default, the window has an unnamed title. Use [fplSetWindowTitle](Window-functions#ga749691670c017b3f4bb28bd24e566f8c) to set a window title on runtime.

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

- Use [fplSetWindowState](Window-functions#ga151b3527451508c434280d693a72c7ce) to change to state the window state to a different one.
- Use [fplGetWindowState](Window-functions#ga218d256f1927335e55ab9b4cc4879bdd) to retrieve the current state of the window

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
> [fplWindowState_Fullscreen](Window-functions#gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48)
> is returned from
> 
> [fplGetWindowState()](Window-functions#ga218d256f1927335e55ab9b4cc4879bdd)
> always.

> **Warning:** The window state
> 
> [fplWindowState_Fullscreen](Window-functions#gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48)
> can never be set.

# <a name="section_category_window_style_clipboard"></a> Reading/Writing the clipboard

FPL can read and write the system clipboard text.

- Use [fplGetClipboardText()](Clipboard-functions#gaf2d578efae41dd4abe1eb8e4bbebfe55) to read the current clipboard text into a destination buffer.
- Use [fplSetClipboardText()](Clipboard-functions#gaa390719b3e282544b468dfa1c90fc963) to overwrite the clipboard text with a new string.

Both functions return a boolean indicating success.

```c
// Write text into the clipboard
("Copied from FPL");

// Read text from the clipboard
char clipboard[256];
if ((clipboard, (clipboard))) {
    ("Clipboard: %s\n", clipboard);
}
```

> **Note:** [fplGetClipboardText()](Clipboard-functions#gaf2d578efae41dd4abe1eb8e4bbebfe55)
> returns false when the clipboard does not contain any text.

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
- [fplGetWindowDisplay()](Display-Monitor-functions#ga819a1f251a7f71c2cd4baec12d807174) gets the display the FPL window is currently on.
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

```c
 primary;
if ((&primary)) {
     modes[64];
    size_t modeCount = (primary., modes, (modes));
    for (size_t i = 0; i < modeCount; ++i) {
        ("%dx%d @ %d Hz, %d bpp\n",
            modes[i].width, modes[i].height,
            modes[i].refreshRate, modes[i].colorBits);
    }
}
```

# <a name="section_category_window_style_notes"></a> Notes

> **Note:** Use
> 
> [fplSetDefaultWindowSettings()](Settings-Configurations#gaf25bec09ab291fed01f325ad04f33a75)
> to initialize a
> 
> [fplWindowSettings](fplWindowSettings-Struct-Reference)
> to a default state.
