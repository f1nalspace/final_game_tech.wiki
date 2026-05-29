# Window events

This category contains types/functions for handling window events. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplEvent](structfpl_event)<br>A structure containing event data for all event types (Window, Keyboard, Mouse, etc.). [More...](structfpl_event#details) |
| struct | [fplKeyboardEvent](structfpl_keyboard_event)<br>A structure containing keyboard event data (Type, Keycode, Mapped key, etc.). [More...](structfpl_keyboard_event#details) |
| struct | [fplMouseEvent](structfpl_mouse_event)<br>A structure containing mouse event data (Type, Button, Position, etc.). [More...](structfpl_mouse_event#details) |
| struct | [fplWindowDropFiles](structfpl_window_drop_files)<br>A structure containing number and dropped files information. [More...](structfpl_window_drop_files#details) |
| struct | [fplWindowEvent](structfpl_window_event)<br>A structure containing window event data (Size, Position, etc.). [More...](structfpl_window_event#details) |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplEventType](#gacec7e6de96579b8bfcd84f8fecc1fb56) { <br> [fplEventType_None](#ggacec7e6de96579b8bfcd84f8fecc1fb56a11eee514c8268f06d242d0fd2907a8b2) , [fplEventType_Window](#ggacec7e6de96579b8bfcd84f8fecc1fb56a3d46620551d97bff24391a15c5bbe9cf) , [fplEventType_Keyboard](#ggacec7e6de96579b8bfcd84f8fecc1fb56a1ba0dbd866635473c086b976e68343b3) , [fplEventType_Mouse](#ggacec7e6de96579b8bfcd84f8fecc1fb56ab4e72637b6713ebcadd9468195e81826) , <br> [fplEventType_Gamepad](#ggacec7e6de96579b8bfcd84f8fecc1fb56aea58e1965a0ef676afa892eddd22911d) <br> }<br>An enumeration of event types (Window, Keyboard, Mouse, etc.). [More...](#gacec7e6de96579b8bfcd84f8fecc1fb56) |
| enum | [fplKeyboardEventType](#gaad20f6a9ecfc1a5d64ab5e9ba5a562db) { [fplKeyboardEventType_None](#ggaad20f6a9ecfc1a5d64ab5e9ba5a562dba0cb83875f6b2b082274c0e6eeaaf0044) , [fplKeyboardEventType_Button](#ggaad20f6a9ecfc1a5d64ab5e9ba5a562dbaa96f26609fcabb482be9c7d87dac40db) , [fplKeyboardEventType_Input](#ggaad20f6a9ecfc1a5d64ab5e9ba5a562dba712f282bae83b18828b80ca1954edf54) }<br>An enumeration of keyboard event types. [More...](#gaad20f6a9ecfc1a5d64ab5e9ba5a562db) |
| enum | [fplMouseEventType](#ga825990da2e7f0093ff60bf3ca1bcf457) { [fplMouseEventType_None](#gga825990da2e7f0093ff60bf3ca1bcf457abcbdb1a5342d2ff48dab8b0b1464eb22) , [fplMouseEventType_Move](#gga825990da2e7f0093ff60bf3ca1bcf457a0fdc5ec8f48ca28e5d3a44e50d90639e) , [fplMouseEventType_Button](#gga825990da2e7f0093ff60bf3ca1bcf457a27dcd27a0200192e13b49ff975f23008) , [fplMouseEventType_Wheel](#gga825990da2e7f0093ff60bf3ca1bcf457a8c1bfd673adf0c4ae2666808137737b9) }<br>An enumeration of mouse event types (Move, ButtonDown, etc.). [More...](#ga825990da2e7f0093ff60bf3ca1bcf457) |
| enum | [fplWindowEventType](#ga0d4a534f85008142221408df6d0f7ffe) { <br> [fplWindowEventType_None](#gga0d4a534f85008142221408df6d0f7ffea602ede2411106936a74cbbbcb487aaf0) , [fplWindowEventType_Resized](#gga0d4a534f85008142221408df6d0f7ffea9ffaf6f82932cd06113080fcfeec8f12) , [fplWindowEventType_GotFocus](#gga0d4a534f85008142221408df6d0f7ffeaec4c0585cab194e742d7f50b26cbd3e4) , [fplWindowEventType_LostFocus](#gga0d4a534f85008142221408df6d0f7ffea35d91fb1669de46ac92f83b71b7061a1) , <br> [fplWindowEventType_Minimized](#gga0d4a534f85008142221408df6d0f7ffea199b7bf4242450d367b777f8a8fa583a) , [fplWindowEventType_Maximized](#gga0d4a534f85008142221408df6d0f7ffeae4bc75af8133419ca3e27d85088a76c2) , [fplWindowEventType_Restored](#gga0d4a534f85008142221408df6d0f7ffea9547eac0cdec9dee5df5ad625823899e) , [fplWindowEventType_DroppedFiles](#gga0d4a534f85008142221408df6d0f7ffeae2bc80912a6f9ed0b336abcdb6f90cc7) , <br> [fplWindowEventType_Exposed](#gga0d4a534f85008142221408df6d0f7ffea8e974ea9502ce127d227c6dedb0b6c34) , [fplWindowEventType_PositionChanged](#gga0d4a534f85008142221408df6d0f7ffea1665b7e5726160be6aed40baa458bebe) , [fplWindowEventType_Closed](#gga0d4a534f85008142221408df6d0f7ffeaaf79397cc2097d1726384dfd3214ff33) , [fplWindowEventType_Shown](#gga0d4a534f85008142221408df6d0f7ffea5660db4a824736946bdd4f25803fbd9c) , <br> [fplWindowEventType_Hidden](#gga0d4a534f85008142221408df6d0f7ffea9b44520de926c0408d31acb209ee1d2f) <br> }<br>An enumeration of window event types (Resized, PositionChanged, etc.). [More...](#ga0d4a534f85008142221408df6d0f7ffe) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplPollEvent](#ga108ef32f7257fb7f7def9104e14a30d7) ([fplEvent](structfpl_event) \*ev)<br>Polls the next event from the internal event queue or from the OS, handles them, and removes it from the queue. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplPollEvents](#gab963a771d8b9c886d6a9ca79fe25b029) (void)<br>Polls all the events from the OS and clears the internal event queue. |

<a name="details"></a>
## Detailed Description

This category contains types/functions for handling window events.

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="gacec7e6de96579b8bfcd84f8fecc1fb56"></a>
## fplEventType

```c
enum fplEventType
```

An enumeration of event types (Window, Keyboard, Mouse, etc.).

| Name | Description |
|---|---|
| <a name="ggacec7e6de96579b8bfcd84f8fecc1fb56a11eee514c8268f06d242d0fd2907a8b2"></a>fplEventType_None | None event type. |
| <a name="ggacec7e6de96579b8bfcd84f8fecc1fb56a3d46620551d97bff24391a15c5bbe9cf"></a>fplEventType_Window | Window event. |
| <a name="ggacec7e6de96579b8bfcd84f8fecc1fb56a1ba0dbd866635473c086b976e68343b3"></a>fplEventType_Keyboard | Keyboard event. |
| <a name="ggacec7e6de96579b8bfcd84f8fecc1fb56ab4e72637b6713ebcadd9468195e81826"></a>fplEventType_Mouse | Mouse event. |
| <a name="ggacec7e6de96579b8bfcd84f8fecc1fb56aea58e1965a0ef676afa892eddd22911d"></a>fplEventType_Gamepad | Gamepad event. |

Definition at line [9822](final__platform__layer_8h_source#l09822) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gaad20f6a9ecfc1a5d64ab5e9ba5a562db"></a>
## fplKeyboardEventType

```c
enum fplKeyboardEventType
```

An enumeration of keyboard event types.

| Name | Description |
|---|---|
| <a name="ggaad20f6a9ecfc1a5d64ab5e9ba5a562dba0cb83875f6b2b082274c0e6eeaaf0044"></a>fplKeyboardEventType_None | None key event type. |
| <a name="ggaad20f6a9ecfc1a5d64ab5e9ba5a562dbaa96f26609fcabb482be9c7d87dac40db"></a>fplKeyboardEventType_Button | Key button event. |
| <a name="ggaad20f6a9ecfc1a5d64ab5e9ba5a562dba712f282bae83b18828b80ca1954edf54"></a>fplKeyboardEventType_Input | Character was entered. |

Definition at line [9758](final__platform__layer_8h_source#l09758) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga825990da2e7f0093ff60bf3ca1bcf457"></a>
## fplMouseEventType

```c
enum fplMouseEventType
```

An enumeration of mouse event types (Move, ButtonDown, etc.).

| Name | Description |
|---|---|
| <a name="gga825990da2e7f0093ff60bf3ca1bcf457abcbdb1a5342d2ff48dab8b0b1464eb22"></a>fplMouseEventType_None | No mouse event type. |
| <a name="gga825990da2e7f0093ff60bf3ca1bcf457a0fdc5ec8f48ca28e5d3a44e50d90639e"></a>fplMouseEventType_Move | Mouse position has been changed. |
| <a name="gga825990da2e7f0093ff60bf3ca1bcf457a27dcd27a0200192e13b49ff975f23008"></a>fplMouseEventType_Button | Mouse button event. |
| <a name="gga825990da2e7f0093ff60bf3ca1bcf457a8c1bfd673adf0c4ae2666808137737b9"></a>fplMouseEventType_Wheel | Mouse wheel event. |

Definition at line [9788](final__platform__layer_8h_source#l09788) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga0d4a534f85008142221408df6d0f7ffe"></a>
## fplWindowEventType

```c
enum fplWindowEventType
```

An enumeration of window event types (Resized, PositionChanged, etc.).

| Name | Description |
|---|---|
| <a name="gga0d4a534f85008142221408df6d0f7ffea602ede2411106936a74cbbbcb487aaf0"></a>fplWindowEventType_None | None window event type. |
| <a name="gga0d4a534f85008142221408df6d0f7ffea9ffaf6f82932cd06113080fcfeec8f12"></a>fplWindowEventType_Resized | Window has been resized. |
| <a name="gga0d4a534f85008142221408df6d0f7ffeaec4c0585cab194e742d7f50b26cbd3e4"></a>fplWindowEventType_GotFocus | Window got focus. |
| <a name="gga0d4a534f85008142221408df6d0f7ffea35d91fb1669de46ac92f83b71b7061a1"></a>fplWindowEventType_LostFocus | Window lost focus. |
| <a name="gga0d4a534f85008142221408df6d0f7ffea199b7bf4242450d367b777f8a8fa583a"></a>fplWindowEventType_Minimized | Window has been minimized. |
| <a name="gga0d4a534f85008142221408df6d0f7ffeae4bc75af8133419ca3e27d85088a76c2"></a>fplWindowEventType_Maximized | Window has been maximized. |
| <a name="gga0d4a534f85008142221408df6d0f7ffea9547eac0cdec9dee5df5ad625823899e"></a>fplWindowEventType_Restored | Window has been restored. |
| <a name="gga0d4a534f85008142221408df6d0f7ffeae2bc80912a6f9ed0b336abcdb6f90cc7"></a>fplWindowEventType_DroppedFiles | Dropped one or more files into the window. |
| <a name="gga0d4a534f85008142221408df6d0f7ffea8e974ea9502ce127d227c6dedb0b6c34"></a>fplWindowEventType_Exposed | Window was exposed. |
| <a name="gga0d4a534f85008142221408df6d0f7ffea1665b7e5726160be6aed40baa458bebe"></a>fplWindowEventType_PositionChanged | Window was moved. |
| <a name="gga0d4a534f85008142221408df6d0f7ffeaaf79397cc2097d1726384dfd3214ff33"></a>fplWindowEventType_Closed | Window was closed. |
| <a name="gga0d4a534f85008142221408df6d0f7ffea5660db4a824736946bdd4f25803fbd9c"></a>fplWindowEventType_Shown | Window was shown. |
| <a name="gga0d4a534f85008142221408df6d0f7ffea9b44520de926c0408d31acb209ee1d2f"></a>fplWindowEventType_Hidden | Window was hidden. |

Definition at line [9695](final__platform__layer_8h_source#l09695) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga108ef32f7257fb7f7def9104e14a30d7"></a>
## fplPollEvent()

```c
fpl_platform_api bool fplPollEvent ( fplEvent * ev)
```

Polls the next event from the internal event queue or from the OS, handles them, and removes it from the queue.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | ev | Reference to the event structure [fplEvent](structfpl_event). |

> **Returns:** Returns false when there are no events left, true otherwise.

> **See also:** [Polling the window events](page_category_window_events#section_category_window_events_polling)

<a name="gab963a771d8b9c886d6a9ca79fe25b029"></a>
## fplPollEvents()

```c
fpl_platform_api void fplPollEvents ( void )
```

Polls all the events from the OS and clears the internal event queue.

> **Warning:** Don't use this function if you want to handle the events. Use
> 
> [fplPollEvent()](#ga108ef32f7257fb7f7def9104e14a30d7)
> instead!

> **See also:** [Ignoring the events](page_category_window_events#section_category_window_events_process)
