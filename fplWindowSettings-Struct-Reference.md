Stores window settings, such as size, title, etc. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplColor32](fplColor32-Union-Reference) | [background](#a91992a135aaf636519deceeb43b1dcee)<br>The background [fplColor32](fplColor32-Union-Reference) for the window when using [fplVideoBackendType_Software](Settings-Configurations#ggacb041e380f4f8521a249aa9f4ef3e927a6eb5fc6f67cb475eb3c40537cf19aa52) or [fplVideoBackendType_None](Settings-Configurations#ggacb041e380f4f8521a249aa9f4ef3e927a65d3333eebe9a9ba55e6aebe36a64ad2). When all RGBA components are zero, the default system background color is used instead. |
| [fplWindowCallbacks](fplWindowCallbacks-Struct-Reference) | [callbacks](#a9e86b62bb8a5aff5081a8183ccd884c3)<br>Window callbacks. |
| uint32_t | [fullscreenRefreshRate](#ad35c569401be12db950d6a75e6647ca9)<br>Fullscreen refresh rate in Hz. |
| [fplWindowSize](fplWindowSize-Struct-Reference) | [fullscreenSize](#a51ae66287792e305c09d9726b988d8e5)<br>Fullscreen size in screen coordinates. |
| [fplImageSource](fplImageSource-Struct-Reference) | [icons](#ac5186bf62beacad162e09b73eec2ea21) \[2\]<br>Window icons (0 = Small, 1 = Large). |
| [fplWindowState](Settings-Configurations#ga56b305a3a99364bd850709a443303ab5) | [initialState](#a696302bb6709c2b7b47d5992b9ea3288)<br>The [fplWindowState](Settings-Configurations#ga56b305a3a99364bd850709a443303ab5) the window starts in, [fplWindowState_Unknown](Settings-Configurations#gga56b305a3a99364bd850709a443303ab5a2d8524e4841abbde5f95d001e4840c2e) is the same as [fplWindowState_Normal](Settings-Configurations#gga56b305a3a99364bd850709a443303ab5a89908396b191dec639b377f5d6fcaa31) and [fplWindowState_Fullscreen](Settings-Configurations#gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48) is the same as isFullscreen. |
| [fplWindowVisibilityState](Settings-Configurations#gaf32d466296dea395f5822d43c732ec43) | [initialVisibility](#a4907c1d32bf89a6b644e9137ed8224a0)<br>The [fplWindowVisibilityState](Settings-Configurations#gaf32d466296dea395f5822d43c732ec43) the window starts with, [fplWindowVisibilityState_Unknown](Settings-Configurations#ggaf32d466296dea395f5822d43c732ec43a35a2880f24d1996e781a593951a63b60) is the same as [fplWindowVisibilityState_Show](Settings-Configurations#ggaf32d466296dea395f5822d43c732ec43a76f341e39d8ed90513a613e5b750e7de). A hidden window has a working video context (e.g. for rendering into framebuffer objects), but is not managed by the window manager and has no taskbar entry. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isDecorated](#af6764f6405057c0abf4d3f23f726d2d4)<br>Is window decorated. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isFloating](#a0b553d08b4d56b73082cdc8a7f6ef00c)<br>Is floating. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isFocusedOnStart](#ad3cc7f802ae9f22e93b94b3d87ae6824)<br>Does the window take the input focus and come to the foreground when it is shown at the start (true), or does the focus stay where it is (false: the window may open behind the active one and gets the focus when the user activates it). The system may refuse the focus to a program that is not in the foreground (Win32 foreground lock, focus stealing prevention of the window manager). A window that starts minimized never takes the focus. For a window that starts hidden the first [fplSetWindowVisibility()](Window-functions#ga9f395bf1464136b7d92fed4ef3ca6661) that shows it is the start: the setting applies there, and a window shown minimized does not take the focus either. Every later show takes the focus, see [fplSetWindowVisibility()](Window-functions#ga9f395bf1464136b7d92fed4ef3ca6661). The focus it gets arrives as [fplWindowEventType_GotFocus](Window-events#gga0d4a534f85008142221408df6d0f7ffeaec4c0585cab194e742d7f50b26cbd3e4). |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isFullscreen](#ab1eb7c23265c43ef5f4ad627f96bb123)<br>Is window in fullscreen mode. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isMonitorPowerPrevented](#a8d5aac5fa56724a80decf8f8cea58a1d)<br>Is monitor power change prevented (true: prevents the monitor from powering off automatically, false: system behavior). |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isResizable](#a82b5f9da0b97fe3ee862a4e7cf1741b0)<br>Is window resizable. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isScreenSaverPrevented](#a84503b30d4cdc8d0baa2087f8197ab0a)<br>Is screen saver prevented (true: prevents the screensaver to kick-in, false: system behavior). |
| char | [title](#ada2f1dfa3887d4088b95ee3636a0045b) \[[FPL_MAX_NAME_LENGTH](Constants#ga4cf691631ae5a1194af899af9a131918)\]<br>Window title. |
| [fplWindowSize](fplWindowSize-Struct-Reference) | [windowSize](#a10b54a60926eb8bca251d56a36a6792e)<br>Window size in screen coordinates. |

<a name="details"></a>
## Detailed Description

Stores window settings, such as size, title, etc.

Definition at line [7279](final-platform-layer-h#l07279) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a91992a135aaf636519deceeb43b1dcee"></a>
## background

```c
fplColor32 fplWindowSettings::background
```

The background [fplColor32](fplColor32-Union-Reference) for the window when using [fplVideoBackendType_Software](Settings-Configurations#ggacb041e380f4f8521a249aa9f4ef3e927a6eb5fc6f67cb475eb3c40537cf19aa52) or [fplVideoBackendType_None](Settings-Configurations#ggacb041e380f4f8521a249aa9f4ef3e927a65d3333eebe9a9ba55e6aebe36a64ad2). When all RGBA components are zero, the default system background color is used instead.

Definition at line [7287](final-platform-layer-h#l07287) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a9e86b62bb8a5aff5081a8183ccd884c3"></a>
## callbacks

```c
fplWindowCallbacks fplWindowSettings::callbacks
```

Window callbacks.

Definition at line [7285](final-platform-layer-h#l07285) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ad35c569401be12db950d6a75e6647ca9"></a>
## fullscreenRefreshRate

```c
uint32_t fplWindowSettings::fullscreenRefreshRate
```

Fullscreen refresh rate in Hz.

Definition at line [7293](final-platform-layer-h#l07293) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a51ae66287792e305c09d9726b988d8e5"></a>
## fullscreenSize

```c
fplWindowSize fplWindowSettings::fullscreenSize
```

Fullscreen size in screen coordinates.

Definition at line [7291](final-platform-layer-h#l07291) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ac5186bf62beacad162e09b73eec2ea21"></a>
## icons

```c
fplImageSource fplWindowSettings::icons[2]
```

Window icons (0 = Small, 1 = Large).

Definition at line [7283](final-platform-layer-h#l07283) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a696302bb6709c2b7b47d5992b9ea3288"></a>
## initialState

```c
fplWindowState fplWindowSettings::initialState
```

The [fplWindowState](Settings-Configurations#ga56b305a3a99364bd850709a443303ab5) the window starts in, [fplWindowState_Unknown](Settings-Configurations#gga56b305a3a99364bd850709a443303ab5a2d8524e4841abbde5f95d001e4840c2e) is the same as [fplWindowState_Normal](Settings-Configurations#gga56b305a3a99364bd850709a443303ab5a89908396b191dec639b377f5d6fcaa31) and [fplWindowState_Fullscreen](Settings-Configurations#gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48) is the same as isFullscreen.

Definition at line [7307](final-platform-layer-h#l07307) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a4907c1d32bf89a6b644e9137ed8224a0"></a>
## initialVisibility

```c
fplWindowVisibilityState fplWindowSettings::initialVisibility
```

The [fplWindowVisibilityState](Settings-Configurations#gaf32d466296dea395f5822d43c732ec43) the window starts with, [fplWindowVisibilityState_Unknown](Settings-Configurations#ggaf32d466296dea395f5822d43c732ec43a35a2880f24d1996e781a593951a63b60) is the same as [fplWindowVisibilityState_Show](Settings-Configurations#ggaf32d466296dea395f5822d43c732ec43a76f341e39d8ed90513a613e5b750e7de). A hidden window has a working video context (e.g. for rendering into framebuffer objects), but is not managed by the window manager and has no taskbar entry.

Definition at line [7309](final-platform-layer-h#l07309) of file [final_platform_layer.h](final-platform-layer-h).

<a name="af6764f6405057c0abf4d3f23f726d2d4"></a>
## isDecorated

```c
fpl_b32 fplWindowSettings::isDecorated
```

Is window decorated.

Definition at line [7297](final-platform-layer-h#l07297) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a0b553d08b4d56b73082cdc8a7f6ef00c"></a>
## isFloating

```c
fpl_b32 fplWindowSettings::isFloating
```

Is floating.

Definition at line [7299](final-platform-layer-h#l07299) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ad3cc7f802ae9f22e93b94b3d87ae6824"></a>
## isFocusedOnStart

```c
fpl_b32 fplWindowSettings::isFocusedOnStart
```

Does the window take the input focus and come to the foreground when it is shown at the start (true), or does the focus stay where it is (false: the window may open behind the active one and gets the focus when the user activates it). The system may refuse the focus to a program that is not in the foreground (Win32 foreground lock, focus stealing prevention of the window manager). A window that starts minimized never takes the focus. For a window that starts hidden the first [fplSetWindowVisibility()](Window-functions#ga9f395bf1464136b7d92fed4ef3ca6661) that shows it is the start: the setting applies there, and a window shown minimized does not take the focus either. Every later show takes the focus, see [fplSetWindowVisibility()](Window-functions#ga9f395bf1464136b7d92fed4ef3ca6661). The focus it gets arrives as [fplWindowEventType_GotFocus](Window-events#gga0d4a534f85008142221408df6d0f7ffeaec4c0585cab194e742d7f50b26cbd3e4).

Definition at line [7311](final-platform-layer-h#l07311) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ab1eb7c23265c43ef5f4ad627f96bb123"></a>
## isFullscreen

```c
fpl_b32 fplWindowSettings::isFullscreen
```

Is window in fullscreen mode.

Definition at line [7301](final-platform-layer-h#l07301) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a8d5aac5fa56724a80decf8f8cea58a1d"></a>
## isMonitorPowerPrevented

```c
fpl_b32 fplWindowSettings::isMonitorPowerPrevented
```

Is monitor power change prevented (true: prevents the monitor from powering off automatically, false: system behavior).

Definition at line [7305](final-platform-layer-h#l07305) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a82b5f9da0b97fe3ee862a4e7cf1741b0"></a>
## isResizable

```c
fpl_b32 fplWindowSettings::isResizable
```

Is window resizable.

Definition at line [7295](final-platform-layer-h#l07295) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a84503b30d4cdc8d0baa2087f8197ab0a"></a>
## isScreenSaverPrevented

```c
fpl_b32 fplWindowSettings::isScreenSaverPrevented
```

Is screen saver prevented (true: prevents the screensaver to kick-in, false: system behavior).

Definition at line [7303](final-platform-layer-h#l07303) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ada2f1dfa3887d4088b95ee3636a0045b"></a>
## title

```c
char fplWindowSettings::title[FPL_MAX_NAME_LENGTH]
```

Window title.

Definition at line [7281](final-platform-layer-h#l07281) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a10b54a60926eb8bca251d56a36a6792e"></a>
## windowSize

```c
fplWindowSize fplWindowSettings::windowSize
```

Window size in screen coordinates.

Definition at line [7289](final-platform-layer-h#l07289) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
