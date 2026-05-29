# fplWindowSettings Struct Reference

Stores window settings, such as size, title, etc. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplColor32](unionfpl_color32) | [background](#a91992a135aaf636519deceeb43b1dcee)<br>The background [fplColor32](unionfpl_color32) for the window when using [fplVideoBackendType_Software](group___settings#ggacb041e380f4f8521a249aa9f4ef3e927a6eb5fc6f67cb475eb3c40537cf19aa52) or [fplVideoBackendType_None](group___settings#ggacb041e380f4f8521a249aa9f4ef3e927a65d3333eebe9a9ba55e6aebe36a64ad2). When all RGBA components are zero, the default system background color is used instead. |
| [fplWindowCallbacks](structfpl_window_callbacks) | [callbacks](#a9e86b62bb8a5aff5081a8183ccd884c3)<br>Window callbacks. |
| uint32_t | [fullscreenRefreshRate](#ad35c569401be12db950d6a75e6647ca9)<br>Fullscreen refresh rate in Hz. |
| [fplWindowSize](structfpl_window_size) | [fullscreenSize](#a51ae66287792e305c09d9726b988d8e5)<br>Fullscreen size in screen coordinates. |
| [fplImageSource](structfpl_image_source) | [icons](#ac5186bf62beacad162e09b73eec2ea21) \[2\]<br>Window icons (0 = Small, 1 = Large). |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isDecorated](#af6764f6405057c0abf4d3f23f726d2d4)<br>Is window decorated. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isFloating](#a0b553d08b4d56b73082cdc8a7f6ef00c)<br>Is floating. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isFullscreen](#ab1eb7c23265c43ef5f4ad627f96bb123)<br>Is window in fullscreen mode. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isMonitorPowerPrevented](#a8d5aac5fa56724a80decf8f8cea58a1d)<br>Is monitor power change prevented (true: prevents the monitor from powering off automatically, false: system behavior). |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isResizable](#a82b5f9da0b97fe3ee862a4e7cf1741b0)<br>Is window resizable. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isScreenSaverPrevented](#a84503b30d4cdc8d0baa2087f8197ab0a)<br>Is screen saver prevented (true: prevents the screensaver to kick-in, false: system behavior). |
| char | [title](#ada2f1dfa3887d4088b95ee3636a0045b) \[[FPL_MAX_NAME_LENGTH](group___constants#ga4cf691631ae5a1194af899af9a131918)\]<br>Window title. |
| [fplWindowSize](structfpl_window_size) | [windowSize](#a10b54a60926eb8bca251d56a36a6792e)<br>Window size in screen coordinates. |

<a name="details"></a>
## Detailed Description

Stores window settings, such as size, title, etc.

Definition at line [6609](final__platform__layer_8h_source#l06609) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a91992a135aaf636519deceeb43b1dcee"></a>
## background

```c
fplColor32 fplWindowSettings::background
```

The background [fplColor32](unionfpl_color32) for the window when using [fplVideoBackendType_Software](group___settings#ggacb041e380f4f8521a249aa9f4ef3e927a6eb5fc6f67cb475eb3c40537cf19aa52) or [fplVideoBackendType_None](group___settings#ggacb041e380f4f8521a249aa9f4ef3e927a65d3333eebe9a9ba55e6aebe36a64ad2). When all RGBA components are zero, the default system background color is used instead.

Definition at line [6617](final__platform__layer_8h_source#l06617) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a9e86b62bb8a5aff5081a8183ccd884c3"></a>
## callbacks

```c
fplWindowCallbacks fplWindowSettings::callbacks
```

Window callbacks.

Definition at line [6615](final__platform__layer_8h_source#l06615) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ad35c569401be12db950d6a75e6647ca9"></a>
## fullscreenRefreshRate

```c
uint32_t fplWindowSettings::fullscreenRefreshRate
```

Fullscreen refresh rate in Hz.

Definition at line [6623](final__platform__layer_8h_source#l06623) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a51ae66287792e305c09d9726b988d8e5"></a>
## fullscreenSize

```c
fplWindowSize fplWindowSettings::fullscreenSize
```

Fullscreen size in screen coordinates.

Definition at line [6621](final__platform__layer_8h_source#l06621) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ac5186bf62beacad162e09b73eec2ea21"></a>
## icons

```c
fplImageSource fplWindowSettings::icons[2]
```

Window icons (0 = Small, 1 = Large).

Definition at line [6613](final__platform__layer_8h_source#l06613) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="af6764f6405057c0abf4d3f23f726d2d4"></a>
## isDecorated

```c
fpl_b32 fplWindowSettings::isDecorated
```

Is window decorated.

Definition at line [6627](final__platform__layer_8h_source#l06627) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a0b553d08b4d56b73082cdc8a7f6ef00c"></a>
## isFloating

```c
fpl_b32 fplWindowSettings::isFloating
```

Is floating.

Definition at line [6629](final__platform__layer_8h_source#l06629) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ab1eb7c23265c43ef5f4ad627f96bb123"></a>
## isFullscreen

```c
fpl_b32 fplWindowSettings::isFullscreen
```

Is window in fullscreen mode.

Definition at line [6631](final__platform__layer_8h_source#l06631) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a8d5aac5fa56724a80decf8f8cea58a1d"></a>
## isMonitorPowerPrevented

```c
fpl_b32 fplWindowSettings::isMonitorPowerPrevented
```

Is monitor power change prevented (true: prevents the monitor from powering off automatically, false: system behavior).

Definition at line [6635](final__platform__layer_8h_source#l06635) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a82b5f9da0b97fe3ee862a4e7cf1741b0"></a>
## isResizable

```c
fpl_b32 fplWindowSettings::isResizable
```

Is window resizable.

Definition at line [6625](final__platform__layer_8h_source#l06625) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a84503b30d4cdc8d0baa2087f8197ab0a"></a>
## isScreenSaverPrevented

```c
fpl_b32 fplWindowSettings::isScreenSaverPrevented
```

Is screen saver prevented (true: prevents the screensaver to kick-in, false: system behavior).

Definition at line [6633](final__platform__layer_8h_source#l06633) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ada2f1dfa3887d4088b95ee3636a0045b"></a>
## title

```c
char fplWindowSettings::title[FPL_MAX_NAME_LENGTH]
```

Window title.

Definition at line [6611](final__platform__layer_8h_source#l06611) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a10b54a60926eb8bca251d56a36a6792e"></a>
## windowSize

```c
fplWindowSize fplWindowSettings::windowSize
```

Window size in screen coordinates.

Definition at line [6619](final__platform__layer_8h_source#l06619) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
