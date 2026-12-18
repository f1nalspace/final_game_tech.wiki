This category contains the Multi variants of the window functions, they take the [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window to work on. [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplWindowHandle](fplWindowHandle-Struct-Reference) \* | [fplWindowCreate](#gaeacf23543e106a495088f3e217650dc2) (const [fplWindowSettings](fplWindowSettings-Struct-Reference) \*settings)<br>Creates an additional window next to the main window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowDestroy](#gac2e2acb7641053d6d67be81828d8d9a0) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Destroys an additional window, the handle is invalid afterwards. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowDisableFullscreenMulti](#gada424123e544d7a1c957d110bd62eb2f) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Switches the given window back to window mode. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowEnableFullscreenMulti](#gaa2aa25435d4d996aaeb2ad11682c5c20) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Enables fullscreen mode of the given window on the nearest display. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowGetClientPositionMulti](#gab4ceee28d4f5569e5bd43078d88005a8) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, [fplWindowPosition](fplWindowPosition-Struct-Reference) \*outPos)<br>Retrieves the position of the client area of the given window in screen coordinates, without the frame and the title bar of the system. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowGetDisplayMulti](#gaa88b03adc77e7df3a4f79bdedbdb6273) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, [fplDisplayInfo](fplDisplayInfo-Struct-Reference) \*outInfo)<br>Gets information about the display the given window is on. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplWindowHandle](fplWindowHandle-Struct-Reference) \* | [fplWindowGetMain](#gae5f27cf23aa579f5525e4536b534d098) (void)<br>Gets the handle of the main window, the window that [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) created with [fplInitFlags_Window](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplWindowHandle](fplWindowHandle-Struct-Reference) \* | [fplWindowGetParentMulti](#ga2a951507ec35b831f5e21d8305681bf3) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Gets the parent of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowGetPositionMulti](#ga25bb492bf1910a20131a1a0475212499) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, [fplWindowPosition](fplWindowPosition-Struct-Reference) \*outPos)<br>Retrieves the absolute position of the given window, the top-left corner of the frame on the screen. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowGetSizeMulti](#gafab60d9236f65af1caca13cb35c6ab00) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, [fplWindowSize](fplWindowSize-Struct-Reference) \*outSize)<br>Retrieves the inner size of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplWindowState](Settings-Configurations#ga56b305a3a99364bd850709a443303ab5) | [fplWindowGetStateMulti](#gae28b49ed58896c3e5fd9cb6f501ed33a) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Gets the state of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplWindowGetTitleMulti](#ga50c3df45e5e7a11cccfe7fda1cfaca89) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, char \*outTitle, const size_t maxOutTitleLength)<br>Retrieves the title of the given window as UTF-8 string. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplWindowVisibilityState](Settings-Configurations#gaf32d466296dea395f5822d43c732ec43) | [fplWindowGetVisibilityMulti](#ga7e2e642396ef054d1c8a1b6ddab4855d) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Gets the visibility state of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowIsDecoratedMulti](#ga2cf5bc862acd3cf0c2570efedec10e7f) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Gets the decorated state of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowIsFloatingMulti](#ga24f756c95989e9519d595eebd5d01818) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Gets the floating state of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowIsFullscreenMulti](#gacdcc4df7f012807299a7efd70c011332) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Gets the fullscreen state of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowIsResizableMulti](#ga2f09bb978e3e8b15ede8674e7d20ed84) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Gets the resizable state of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowIsRunningMulti](#gae7040bd33cf8fcc1c95147fff466a583) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Gets the running state of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetClientPositionMulti](#gaed2f962f22b3288f954f4d14bb3b440c) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const int32_t left, const int32_t top)<br>Moves the given window so that its client area starts at the given position in screen coordinates. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetCursorEnabledMulti](#ga872fcee74cf325d2be587591addf38e5) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const bool value)<br>Enables or disables the cursor of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetDecoratedMulti](#ga81823dcb7478fa1944458af223fec3c1) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const bool value)<br>Enables or disables the decoration (titlebar, border, etc.) of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetFloatingMulti](#ga9fbe51e12280094821e3a5b9eeb41ac5) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const bool value)<br>Enables or disables the given window being always on top. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetFullscreenRectMulti](#ga20d865e5740d05c448bc1fc083a84311) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const bool value, const int32_t x, const int32_t y, const int32_t width, const int32_t height)<br>Enables or disables fullscreen mode of the given window, based on the given rectangle. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetFullscreenSizeMulti](#ga99f26c9f3a8c303fbd2a63899d849cdb) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const bool value, const uint32_t fullscreenWidth, const uint32_t fullscreenHeight, const uint32_t refreshRate)<br>Enables or disables fullscreen mode of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetParentMulti](#ga04b43bba5e37457ed3f3d8b2bbaab10d) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, [fplWindowHandle](fplWindowHandle-Struct-Reference) \*parent)<br>Sets the parent of an additional window, the window stays in front of its parent. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetPositionMulti](#gaf12539349afa48d71bb16693711500a8) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const int32_t left, const int32_t top)<br>Changes the absolute position of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetResizableMulti](#gac929dfccdba6b032669c587a70c1fd29) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const bool value)<br>Enables or disables the ability to resize the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetSizeMulti](#ga0856f214fc3c7c92eb07ba7d7b2d64b1) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const uint32_t width, const uint32_t height)<br>Resizes the inner area of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetStateMulti](#gae6f963456ca4ab55077089160486c6fd) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const [fplWindowState](Settings-Configurations#ga56b305a3a99364bd850709a443303ab5) newState)<br>Changes the state of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetTitleMulti](#ga74d013008ed4a4f0da1129e2f32c38e3) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const char \*title)<br>Changes the title of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplWindowSetVisibilityMulti](#gad706f63d17cf1acb3dc7de949bdfc868) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const [fplWindowVisibilityState](Settings-Configurations#gaf32d466296dea395f5822d43c732ec43) newVisibility)<br>Hides or shows the given window. |

<a name="details"></a>
## Detailed Description

This category contains the Multi variants of the window functions, they take the [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window to work on.

> **Note:** Every handle works, also the one of the main window from
> 
> [fplWindowGetMain()](#gae5f27cf23aa579f5525e4536b534d098)
> . The functions without a handle are the same as their Multi variant with the main window.

An invalid or destroyed handle is reported as an error and the function returns false, zero or the unknown state. A function also returns false when the window system does not support what it is asked for.

<a name="doc-func-members"></a>
## Function Documentation

<a name="gaeacf23543e106a495088f3e217650dc2"></a>
## fplWindowCreate()

```c
fpl_common_api fplWindowHandle * fplWindowCreate ( const fplWindowSettings * settings)
```

Creates an additional window next to the main window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | settings | The [fplWindowSettings](fplWindowSettings-Struct-Reference) of the new window, null for the defaults of [fplSetDefaultWindowSettings()](Settings-Configurations#gaf25bec09ab291fed01f325ad04f33a75). |

> **Returns:** Returns the handle of the new window, null when there is no main window or the window could not be created.

> **Note:** The settings for the screen saver and the monitor power apply to the application, they are taken from the main window only.

Closing an additional window pushes
> 
> [fplWindowEventType_Closed](Window-events#gga0d4a534f85008142221408df6d0f7ffeaaf79397cc2097d1726384dfd3214ff33)
> with its handle and
> 
> [fplWindowIsRunningMulti()](#gae7040bd33cf8fcc1c95147fff466a583)
> returns false, but the window stays until
> 
> [fplWindowDestroy()](#gac2e2acb7641053d6d67be81828d8d9a0)
> is called. Closing the main window ends the application as before.

The mouse grab, the relative mouse mode, the keyboard grab and the cursor warp are only available for the main window.

All additional windows are destroyed by
> 
> [fplPlatformRelease()](Platform-functions#gab7c4dbe38171030081703f71f777f9bd)
> .

With the OpenGL video backend the rendering context of the main window draws into the new window too, see
> 
> [fplVideoMakeCurrentMulti()](Video-functions#gab265265c6eb3ecebace7f031047d62a7)
> . Only the main window waits for the vertical synchronisation. The other video backends draw into the main window only.

<a name="gac2e2acb7641053d6d67be81828d8d9a0"></a>
## fplWindowDestroy()

```c
fpl_common_api bool fplWindowDestroy ( fplWindowHandle * window)
```

Destroys an additional window, the handle is invalid afterwards.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) from [fplWindowCreate()](#gaeacf23543e106a495088f3e217650dc2). |

> **Returns:** Returns true when the window was destroyed, false for an invalid handle or the main window (use
> 
> [fplWindowShutdown()](Window-functions#ga6d8b16dd7710ccae49469df3fa49cbc2)
> for that).

> **Note:** Events of the window that are still in the queue keep the old handle, compare it only.

<a name="gada424123e544d7a1c957d110bd62eb2f"></a>
## fplWindowDisableFullscreenMulti()

```c
fpl_common_api bool fplWindowDisableFullscreenMulti ( fplWindowHandle * window)
```

Switches the given window back to window mode.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns true when the window was changed to window mode, false otherwise.

> **See also:** [fplDisableWindowFullscreen()](Window-functions#ga079fd55f518bc1107478f09a4ef055c3)

<a name="gaa2aa25435d4d996aaeb2ad11682c5c20"></a>
## fplWindowEnableFullscreenMulti()

```c
fpl_common_api bool fplWindowEnableFullscreenMulti ( fplWindowHandle * window)
```

Enables fullscreen mode of the given window on the nearest display.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns true when the window was changed to fullscreen mode, false otherwise.

> **See also:** [fplEnableWindowFullscreen()](Window-functions#ga6e58033705de2284f1784fc51a317b1f)

<a name="gab4ceee28d4f5569e5bd43078d88005a8"></a>
## fplWindowGetClientPositionMulti()

```c
fpl_common_api bool fplWindowGetClientPositionMulti ( fplWindowHandle * window, fplWindowPosition * outPos )
```

Retrieves the position of the client area of the given window in screen coordinates, without the frame and the title bar of the system.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window, [fplWindowGetMain()](#gae5f27cf23aa579f5525e4536b534d098) for the main window. |
| \[out\] | outPos | Reference to the window position structure. |

> **Returns:** Returns true when the position was retrieved.

> **Note:** The position of a mouse event plus this position is the position of the cursor on the screen, also for a window that is moved while the cursor is on it.

> **See also:** [fplWindowSetClientPositionMulti()](#gaed2f962f22b3288f954f4d14bb3b440c)

<a name="gaa88b03adc77e7df3a4f79bdedbdb6273"></a>
## fplWindowGetDisplayMulti()

```c
fpl_common_api bool fplWindowGetDisplayMulti ( fplWindowHandle * window, fplDisplayInfo * outInfo )
```

Gets information about the display the given window is on.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[out\] | outInfo | Reference to the display information structure [fplDisplayInfo](fplDisplayInfo-Struct-Reference). |

> **Returns:** Returns true when the display for the window was found, false otherwise.

> **See also:** [fplGetWindowDisplay()](Display-Monitor-functions#ga35c473ca4b41a703233a8014a9259b2d)

<a name="gae5f27cf23aa579f5525e4536b534d098"></a>
## fplWindowGetMain()

```c
fpl_common_api fplWindowHandle * fplWindowGetMain ( void )
```

Gets the handle of the main window, the window that [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) created with [fplInitFlags_Window](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b).

> **Returns:** Returns the handle of the main window, null when there is no window.

<a name="ga2a951507ec35b831f5e21d8305681bf3"></a>
## fplWindowGetParentMulti()

```c
fpl_common_api fplWindowHandle * fplWindowGetParentMulti ( fplWindowHandle * window)
```

Gets the parent of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns the parent set with
> 
> [fplWindowSetParentMulti()](#ga04b43bba5e37457ed3f3d8b2bbaab10d)
> , null when the window has none.

<a name="ga25bb492bf1910a20131a1a0475212499"></a>
## fplWindowGetPositionMulti()

```c
fpl_common_api bool fplWindowGetPositionMulti ( fplWindowHandle * window, fplWindowPosition * outPos )
```

Retrieves the absolute position of the given window, the top-left corner of the frame on the screen.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[out\] | outPos | Reference to the window position structure. |

> **Returns:** Returns true when the position was retrieved.

> **See also:** [fplGetWindowPosition()](Window-functions#gac6fe78abd4453e7649cf6c6cdde088f3)

[fplWindowGetClientPositionMulti()](#gab4ceee28d4f5569e5bd43078d88005a8)

<a name="gafab60d9236f65af1caca13cb35c6ab00"></a>
## fplWindowGetSizeMulti()

```c
fpl_common_api bool fplWindowGetSizeMulti ( fplWindowHandle * window, fplWindowSize * outSize )
```

Retrieves the inner size of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[out\] | outSize | Reference to the window size structure. |

> **Returns:** Returns true when the size was retrieved.

> **See also:** [fplGetWindowSize()](Window-functions#ga94dce1f8388b1b69de23453b6e2f85d8)

<a name="gae28b49ed58896c3e5fd9cb6f501ed33a"></a>
## fplWindowGetStateMulti()

```c
fpl_common_api fplWindowState fplWindowGetStateMulti ( fplWindowHandle * window)
```

Gets the state of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns the
> 
> [fplWindowState](Settings-Configurations#ga56b305a3a99364bd850709a443303ab5)
> of the window.

> **See also:** [fplGetWindowState()](Window-functions#ga6929ccb28820aed9bd6dfc2ea236e899)

<a name="ga50c3df45e5e7a11cccfe7fda1cfaca89"></a>
## fplWindowGetTitleMulti()

```c
fpl_common_api size_t fplWindowGetTitleMulti ( fplWindowHandle * window, char * outTitle, const size_t maxOutTitleLength )
```

Retrieves the title of the given window as UTF-8 string.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[out\] | outTitle | Pointer to the output title buffer, may be null to query the required size. |
| \[in\] | maxOutTitleLength | Maximum number of characters for the output buffer. |

> **Returns:** Returns the number of characters of the title, zero on errors.

> **See also:** [fplGetWindowTitle()](Window-functions#gadd6413872434e9d1a8cddf8bf5739c74)

<a name="ga7e2e642396ef054d1c8a1b6ddab4855d"></a>
## fplWindowGetVisibilityMulti()

```c
fpl_common_api fplWindowVisibilityState fplWindowGetVisibilityMulti ( fplWindowHandle * window)
```

Gets the visibility state of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns the
> 
> [fplWindowVisibilityState](Settings-Configurations#gaf32d466296dea395f5822d43c732ec43)
> of the window.

> **See also:** [fplGetWindowVisibility()](Window-functions#ga9877586583c22efd424bc90ec3c69ca5)

<a name="ga2cf5bc862acd3cf0c2570efedec10e7f"></a>
## fplWindowIsDecoratedMulti()

```c
fpl_common_api bool fplWindowIsDecoratedMulti ( fplWindowHandle * window)
```

Gets the decorated state of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns true when the window is decorated.

> **See also:** [fplIsWindowDecorated()](Window-functions#gab6c84ffdfc7706c0cc62307ac5cdd198)

<a name="ga24f756c95989e9519d595eebd5d01818"></a>
## fplWindowIsFloatingMulti()

```c
fpl_common_api bool fplWindowIsFloatingMulti ( fplWindowHandle * window)
```

Gets the floating state of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns true when the window is floating (always on top).

> **See also:** [fplIsWindowFloating()](Window-functions#ga457196f737ead750544c32cadfc6b81f)

<a name="gacdcc4df7f012807299a7efd70c011332"></a>
## fplWindowIsFullscreenMulti()

```c
fpl_common_api bool fplWindowIsFullscreenMulti ( fplWindowHandle * window)
```

Gets the fullscreen state of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns true when the window is in fullscreen mode.

> **See also:** [fplIsWindowFullscreen()](Window-functions#ga7a72d292c49b355bc065c67ec6fd1c25)

<a name="ga2f09bb978e3e8b15ede8674e7d20ed84"></a>
## fplWindowIsResizableMulti()

```c
fpl_common_api bool fplWindowIsResizableMulti ( fplWindowHandle * window)
```

Gets the resizable state of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns true when the window is resizable.

> **See also:** [fplIsWindowResizable()](Window-functions#ga531689976618ac4d92a075fb634e99dd)

<a name="gae7040bd33cf8fcc1c95147fff466a583"></a>
## fplWindowIsRunningMulti()

```c
fpl_common_api bool fplWindowIsRunningMulti ( fplWindowHandle * window)
```

Gets the running state of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns true while the window is running, false after it was closed.

> **See also:** [fplIsWindowRunning()](Window-functions#ga2eb0e8f3ef2e649f3c094c9c667f5095)

<a name="gaed2f962f22b3288f954f4d14bb3b440c"></a>
## fplWindowSetClientPositionMulti()

```c
fpl_common_api bool fplWindowSetClientPositionMulti ( fplWindowHandle * window, const int32_t left, const int32_t top )
```

Moves the given window so that its client area starts at the given position in screen coordinates.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window, [fplWindowGetMain()](#gae5f27cf23aa579f5525e4536b534d098) for the main window. |
| \[in\] | left | The left position of the client area in screen units. |
| \[in\] | top | The top position of the client area in screen units. |

> **Returns:** Returns true when the move was requested (\[Win32\] not while the window is minimized).

> **Note:** The move does not show, activate or raise the window, a hidden window gets the position when it is shown.

\[X11\] The window manager decides the final position. Before it framed a decorated window the first time, the size of the frame is not known, the window may end up lower by the height of the title bar then.

> **See also:** [fplWindowGetClientPositionMulti()](#gab4ceee28d4f5569e5bd43078d88005a8)

<a name="ga872fcee74cf325d2be587591addf38e5"></a>
## fplWindowSetCursorEnabledMulti()

```c
fpl_common_api bool fplWindowSetCursorEnabledMulti ( fplWindowHandle * window, const bool value )
```

Enables or disables the cursor of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[in\] | value | The new cursor visibility state. |

> **Returns:** Returns true when the cursor state was set.

> **See also:** [fplSetWindowCursorEnabled()](Window-functions#ga66bbb54ac480126587d32450a6593bc1)

<a name="ga81823dcb7478fa1944458af223fec3c1"></a>
## fplWindowSetDecoratedMulti()

```c
fpl_common_api bool fplWindowSetDecoratedMulti ( fplWindowHandle * window, const bool value )
```

Enables or disables the decoration (titlebar, border, etc.) of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[in\] | value | The new decorated state. |

> **Returns:** Returns true when the state was applied, false while the window is in fullscreen (\[Win32\]).

> **See also:** [fplSetWindowDecorated()](Window-functions#ga54d1760fed11eedaacbd1da68ad6ffd3)

<a name="ga9fbe51e12280094821e3a5b9eeb41ac5"></a>
## fplWindowSetFloatingMulti()

```c
fpl_common_api bool fplWindowSetFloatingMulti ( fplWindowHandle * window, const bool value )
```

Enables or disables the given window being always on top.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[in\] | value | The new floating state. |

> **Returns:** Returns true when the state was applied or requested, false while the window is in fullscreen (\[Win32\]).

> **See also:** [fplSetWindowFloating()](Window-functions#ga4e3a1e00084bc326b5a1177b73516d2c)

<a name="ga20d865e5740d05c448bc1fc083a84311"></a>
## fplWindowSetFullscreenRectMulti()

```c
fpl_common_api bool fplWindowSetFullscreenRectMulti ( fplWindowHandle * window, const bool value, const int32_t x, const int32_t y, const int32_t width, const int32_t height )
```

Enables or disables fullscreen mode of the given window, based on the given rectangle.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[in\] | value | The new fullscreen state. |
| \[in\] | x | The left position in virtual screen coordinates. |
| \[in\] | y | The top position in virtual screen coordinates. |
| \[in\] | width | The width in virtual screen coordinates. |
| \[in\] | height | The height in virtual screen coordinates. |

> **Returns:** Returns true when the window was changed to the desired fullscreen mode, false otherwise.

> **See also:** [fplSetWindowFullscreenRect()](Window-functions#gab3086e9ca9c1bbebb2ef460d44e2ea56)

<a name="ga99f26c9f3a8c303fbd2a63899d849cdb"></a>
## fplWindowSetFullscreenSizeMulti()

```c
fpl_common_api bool fplWindowSetFullscreenSizeMulti ( fplWindowHandle * window, const bool value, const uint32_t fullscreenWidth, const uint32_t fullscreenHeight, const uint32_t refreshRate )
```

Enables or disables fullscreen mode of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[in\] | value | The new fullscreen state. |
| \[in\] | fullscreenWidth | The fullscreen width in screen units. When set to zero, the desktop default is used. |
| \[in\] | fullscreenHeight | The fullscreen height in screen units. When set to zero, the desktop default is used. |
| \[in\] | refreshRate | The refresh rate in Hz. When set to zero, the desktop default is used. |

> **Returns:** Returns true when the window was changed to the desired fullscreen mode, false otherwise.

> **Note:** \[X11\] The size and the refresh rate are ignored, the display mode is never changed and the window goes fullscreen in the current display mode.

> **See also:** [fplSetWindowFullscreenSize()](Window-functions#ga873459d22dbf4a753d2b81acbc653134)

<a name="ga04b43bba5e37457ed3f3d8b2bbaab10d"></a>
## fplWindowSetParentMulti()

```c
fpl_common_api bool fplWindowSetParentMulti ( fplWindowHandle * window, fplWindowHandle * parent )
```

Sets the parent of an additional window, the window stays in front of its parent.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of an additional window. |
| \[in\] | parent | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the parent, the main window or another additional window, null removes the parent. |

> **Returns:** Returns true when the parent was set, false for the main window, an unknown parent or a parent that is the window itself or one of its children.

> **Note:** Without a parent the window manager decides whether a window shown without the focus comes in front of the active window, KWin puts it behind.

\[Win32\] The parent is the owner of the window, the window is minimized and restored together with it.

\[X11\] The parent is set as WM_TRANSIENT_FOR and the window becomes a utility window (_NET_WM_WINDOW_TYPE_UTILITY), window managers like KWin show and close it without a fade animation. A parent set after the window is shown comes too late for the fade-in.

Destroying the parent removes it from its children, the children stay.

> **See also:** [fplWindowGetParentMulti()](#ga2a951507ec35b831f5e21d8305681bf3)

<a name="gaf12539349afa48d71bb16693711500a8"></a>
## fplWindowSetPositionMulti()

```c
fpl_common_api bool fplWindowSetPositionMulti ( fplWindowHandle * window, const int32_t left, const int32_t top )
```

Changes the absolute position of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[in\] | left | The left position in screen units. |
| \[in\] | top | The top position in screen units. |

> **Returns:** Returns true when the move was requested (\[Win32\] only while the window is shown normally).

> **See also:** [fplSetWindowPosition()](Window-functions#ga3924b7af5ef9d165edf408a92dbdba80)

<a name="gac929dfccdba6b032669c587a70c1fd29"></a>
## fplWindowSetResizableMulti()

```c
fpl_common_api bool fplWindowSetResizableMulti ( fplWindowHandle * window, const bool value )
```

Enables or disables the ability to resize the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[in\] | value | The new resizable state. |

> **Returns:** Returns true when the state was applied, false while the window is in fullscreen (\[Win32\] or not decorated).

> **See also:** [fplSetWindowResizeable()](Window-functions#ga674e4a092f00bafbd14d69d161f16d72)

<a name="ga0856f214fc3c7c92eb07ba7d7b2d64b1"></a>
## fplWindowSetSizeMulti()

```c
fpl_common_api bool fplWindowSetSizeMulti ( fplWindowHandle * window, const uint32_t width, const uint32_t height )
```

Resizes the inner area of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[in\] | width | The new width in screen units. |
| \[in\] | height | The new height in screen units. |

> **Returns:** Returns true when the resize was requested.

> **See also:** [fplSetWindowSize()](Window-functions#ga8feece36ac0a26f6aed88eda46ad7781)

<a name="gae6f963456ca4ab55077089160486c6fd"></a>
## fplWindowSetStateMulti()

```c
fpl_common_api bool fplWindowSetStateMulti ( fplWindowHandle * window, const fplWindowState newState )
```

Changes the state of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[in\] | newState | The new [fplWindowState](Settings-Configurations#ga56b305a3a99364bd850709a443303ab5). |

> **Returns:** Returns true when the state was changed or remembered for a hidden window, false otherwise.

> **See also:** [fplSetWindowState()](Window-functions#ga8a43a188d25783c3e8956cdf0a8dadce)

<a name="ga74d013008ed4a4f0da1129e2f32c38e3"></a>
## fplWindowSetTitleMulti()

```c
fpl_common_api bool fplWindowSetTitleMulti ( fplWindowHandle * window, const char * title )
```

Changes the title of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[in\] | title | The new title as UTF-8 string. |

> **Returns:** Returns true when the title was set.

> **See also:** [fplSetWindowTitle()](Window-functions#ga0324cd21d18f99d845ffc930bb0bb6be)

<a name="gad706f63d17cf1acb3dc7de949bdfc868"></a>
## fplWindowSetVisibilityMulti()

```c
fpl_common_api bool fplWindowSetVisibilityMulti ( fplWindowHandle * window, const fplWindowVisibilityState newVisibility )
```

Hides or shows the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[in\] | newVisibility | The new [fplWindowVisibilityState](Settings-Configurations#gaf32d466296dea395f5822d43c732ec43). |

> **Returns:** Returns true when the window has the requested visibility, false for an unknown visibility state.

> **See also:** [fplSetWindowVisibility()](Window-functions#ga9f395bf1464136b7d92fed4ef3ca6661)
