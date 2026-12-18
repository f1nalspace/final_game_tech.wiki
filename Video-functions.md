This category contains functions for retrieving or resizing the video buffer. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplVideoBackBuffer](fplVideoBackBuffer-Struct-Reference)<br>A structure containing video backbuffer properties. [More...](fplVideoBackBuffer-Struct-Reference#details) |
| struct | [fplVideoRect](fplVideoRect-Struct-Reference)<br>A structure defining a video rectangle's position and size. [More...](fplVideoRect-Struct-Reference#details) |
| union | [fplVideoRequirements](fplVideoRequirements-Union-Reference)<br>Stores the video requirements for the desired video backend. [More...](fplVideoRequirements-Union-Reference#details) |
| struct | [fplVideoRequirementsVulkan](fplVideoRequirementsVulkan-Struct-Reference)<br>Stores the requirements for the Vulkan video backend. [More...](fplVideoRequirementsVulkan-Struct-Reference#details) |
| struct | [fplVideoSurface](fplVideoSurface-Struct-Reference)<br>Stores the surface properties for the active video backend. [More...](fplVideoSurface-Struct-Reference#details) |
| struct | [fplVideoSurfaceOpenGL](fplVideoSurfaceOpenGL-Struct-Reference)<br>Stores the surface properties for the OpenGL video backend. [More...](fplVideoSurfaceOpenGL-Struct-Reference#details) |
| struct | [fplVideoSurfaceVulkan](fplVideoSurfaceVulkan-Struct-Reference)<br>Stores the surface properties for the Vulkan video backend. [More...](fplVideoSurfaceVulkan-Struct-Reference#details) |
| union | [fplVideoWindow](fplVideoWindow-Union-Reference)<br>Stores the video window handles. [More...](fplVideoWindow-Union-Reference#details) |

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [FPL_OPENGL_VERSION_INDEX_LEGACY_FALLBACK](#ga5a334ffe4eb2c4fe8de172474a00fc06)<br>[fplVideoSurfaceOpenGL::versionIndex](fplVideoSurfaceOpenGL-Struct-Reference#a48f456017789d30f4c7f623a0ab33533) of a legacy context that was kept, because no modern context could be created. |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplVideoRect](fplVideoRect-Struct-Reference) | [fplCreateVideoRectFromLTRB](#gaeddfb760d9c032facdee5315a7f240f2) (int32_t left, int32_t top, int32_t right, int32_t bottom)<br>Makes a video rectangle from a LTRB rectangle. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplVideoBackBuffer](fplVideoBackBuffer-Struct-Reference) \* | [fplGetVideoBackBuffer](#ga0881fc916d85aa12015534745b57b8d7) (void)<br>Retrieves the pointer to the current video backbuffer. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplGetVideoBackendName](#gabb14aedb814c2ea861ade09ba5f85401) ([fplVideoBackendType](Settings-Configurations#gacb041e380f4f8521a249aa9f4ef3e927) backendType)<br>Gets a string that represents the given video backend. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplVideoBackendType](Settings-Configurations#gacb041e380f4f8521a249aa9f4ef3e927) | [fplGetVideoBackendType](#ga8dfa9889f435d8d0961496cc009fd3aa) (void)<br>Gets the current video backend. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const void \* | [fplGetVideoProcedure](#ga36d8a99ac55729f172e703206e35a521) (const char \*procName)<br>Gets the procedure by the specified name from the active video backend. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplGetVideoRequirements](#gab02cdbaca9424699e695d3f6426b6a3f) (const [fplVideoBackendType](Settings-Configurations#gacb041e380f4f8521a249aa9f4ef3e927) backendType, [fplVideoRequirements](fplVideoRequirements-Union-Reference) \*requirements)<br>Gets the video requirements for the specified video backend. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const [fplVideoSurface](fplVideoSurface-Struct-Reference) \* | [fplGetVideoSurface](#ga27e4503e1559cd73ef2db8beea30c629) (void)<br>Gets the current video surface that stores all handles used for the active video backend. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplResizeVideoBackBuffer](#gaae39d2ae39ba2f7e8004a87cc88c2221) (const uint32_t width, const uint32_t height)<br>Resizes the current video backbuffer. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplVideoFlip](#ga19b956f108b9647b293a6366b0d8b63f) (void)<br>Forces the window to be redrawn or to swap the back/front buffer. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplVideoFlipMulti](#ga2601ee78dbaec117dbbc90b9ffe4db00) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Forces the given window to be redrawn or to swap its back/front buffer. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplVideoBackBuffer](fplVideoBackBuffer-Struct-Reference) \* | [fplVideoGetBackBufferMulti](#ga9c8faf3126212b304a2eea5b022a0234) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Retrieves the pointer to the video backbuffer of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const [fplVideoSurface](fplVideoSurface-Struct-Reference) \* | [fplVideoGetSurfaceMulti](#gaf41b5fc7d26ecf928451589aa2287185) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Gets the video surface of the given window. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplVideoMakeCurrentMulti](#gab265265c6eb3ecebace7f031047d62a7) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window)<br>Makes the rendering context current for the given window, rendering goes into that window until another window is made current. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplVideoResizeBackBufferMulti](#ga4b515ffed6047680f146814b8e94e6a1) ([fplWindowHandle](fplWindowHandle-Struct-Reference) \*window, const uint32_t width, const uint32_t height)<br>Resizes the video backbuffer of the given window. |

<a name="details"></a>
## Detailed Description

This category contains functions for retrieving or resizing the video buffer.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="ga5a334ffe4eb2c4fe8de172474a00fc06"></a>
## FPL_OPENGL_VERSION_INDEX_LEGACY_FALLBACK

```c
#define FPL_OPENGL_VERSION_INDEX_LEGACY_FALLBACK
```

[fplVideoSurfaceOpenGL::versionIndex](fplVideoSurfaceOpenGL-Struct-Reference#a48f456017789d30f4c7f623a0ab33533) of a legacy context that was kept, because no modern context could be created.

Definition at line [11827](final-platform-layer-h#l11827) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="gaeddfb760d9c032facdee5315a7f240f2"></a>
## fplCreateVideoRectFromLTRB()

```c
fpl_common_api fplVideoRect fplCreateVideoRectFromLTRB ( int32_t left, int32_t top, int32_t right, int32_t bottom )
```

Makes a video rectangle from a LTRB rectangle.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | left | The left position in screen units. |
| \[in\] | top | The top position in screen units. |
| \[in\] | right | The right position in screen units. |
| \[in\] | bottom | The bottom position in screen units. |

> **Returns:** Returns the computed video rectangle.

<a name="ga0881fc916d85aa12015534745b57b8d7"></a>
## fplGetVideoBackBuffer()

```c
fpl_common_api fplVideoBackBuffer * fplGetVideoBackBuffer ( void )
```

Retrieves the pointer to the current video backbuffer.

> **Returns:** Returns the pointer to the current video backbuffer
> 
> [fplVideoBackBuffer](fplVideoBackBuffer-Struct-Reference)
> .

> **Warning:** Do not release this memory by any means, otherwise you will corrupt heap memory!

> **See also:** [fplVideoGetBackBufferMulti()](#ga9c8faf3126212b304a2eea5b022a0234)

<a name="gabb14aedb814c2ea861ade09ba5f85401"></a>
## fplGetVideoBackendName()

```c
fpl_common_api const char * fplGetVideoBackendName ( fplVideoBackendType backendType)
```

Gets a string that represents the given video backend.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | backendType | The video backend type [fplVideoBackendType](Settings-Configurations#gacb041e380f4f8521a249aa9f4ef3e927). |

> **Returns:** Returns a string for the given video backend type.

<a name="ga8dfa9889f435d8d0961496cc009fd3aa"></a>
## fplGetVideoBackendType()

```c
fpl_common_api fplVideoBackendType fplGetVideoBackendType ( void )
```

Gets the current video backend.

> **Returns:** Returns the current video backend type.

<a name="ga36d8a99ac55729f172e703206e35a521"></a>
## fplGetVideoProcedure()

```c
fpl_common_api const void * fplGetVideoProcedure ( const char * procName)
```

Gets the procedure by the specified name from the active video backend.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | procName | The name of the procedure. |

> **Returns:** Returns the function pointer of the procedure.

<a name="gab02cdbaca9424699e695d3f6426b6a3f"></a>
## fplGetVideoRequirements()

```c
fpl_common_api bool fplGetVideoRequirements ( const fplVideoBackendType backendType, fplVideoRequirements * requirements )
```

Gets the video requirements for the specified video backend.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | backendType | The video backend type [fplVideoBackendType](Settings-Configurations#gacb041e380f4f8521a249aa9f4ef3e927). |
| \[out\] | requirements | Reference to the video requirements [fplVideoRequirements](fplVideoRequirements-Union-Reference). |

> **Returns:** Returns true when the video requirements are filled out, false otherwise.

<a name="ga27e4503e1559cd73ef2db8beea30c629"></a>
## fplGetVideoSurface()

```c
fpl_common_api const fplVideoSurface * fplGetVideoSurface ( void )
```

Gets the current video surface that stores all handles used for the active video backend.

> **Returns:** The resulting video surface reference
> 
> [fplVideoSurface](fplVideoSurface-Struct-Reference)
> .

> **See also:** [fplVideoGetSurfaceMulti()](#gaf41b5fc7d26ecf928451589aa2287185)

<a name="gaae39d2ae39ba2f7e8004a87cc88c2221"></a>
## fplResizeVideoBackBuffer()

```c
fpl_common_api bool fplResizeVideoBackBuffer ( const uint32_t width, const uint32_t height )
```

Resizes the current video backbuffer.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | width | The width in pixels. |
| \[in\] | height | The height in pixels. |

> **Returns:** Returns true when the video backbuffer could be resized, false otherwise.

> **See also:** [fplVideoResizeBackBufferMulti()](#ga4b515ffed6047680f146814b8e94e6a1)

<a name="ga19b956f108b9647b293a6366b0d8b63f"></a>
## fplVideoFlip()

```c
fpl_common_api void fplVideoFlip ( void )
```

Forces the window to be redrawn or to swap the back/front buffer.

> **See also:** [fplVideoFlipMulti()](#ga2601ee78dbaec117dbbc90b9ffe4db00)

<a name="ga2601ee78dbaec117dbbc90b9ffe4db00"></a>
## fplVideoFlipMulti()

```c
fpl_common_api bool fplVideoFlipMulti ( fplWindowHandle * window)
```

Forces the given window to be redrawn or to swap its back/front buffer.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns true when the frame was presented, false for an unknown window, without video or when the video backend does not draw into the window.

> **Note:** Every video backend draws into every window. With Vulkan the application presents by itself, this function does nothing then and returns true.

A window that is not current is made current for the swap, see
> 
> [fplVideoMakeCurrentMulti()](#gab265265c6eb3ecebace7f031047d62a7)
> .

The software video backend shows the backbuffer of the window, see
> 
> [fplVideoGetBackBufferMulti()](#ga9c8faf3126212b304a2eea5b022a0234)
> .

> **See also:** [fplVideoFlip()](#ga19b956f108b9647b293a6366b0d8b63f)

<a name="ga9c8faf3126212b304a2eea5b022a0234"></a>
## fplVideoGetBackBufferMulti()

```c
fpl_common_api fplVideoBackBuffer * fplVideoGetBackBufferMulti ( fplWindowHandle * window)
```

Retrieves the pointer to the video backbuffer of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns the pointer to the video backbuffer
> 
> [fplVideoBackBuffer](fplVideoBackBuffer-Struct-Reference)
> of the window, null for an unknown window, without video or when the video backend has no backbuffer.

> **Note:** Every window has its own backbuffer with the software video backend,
> 
> [fplVideoFlipMulti()](#ga2601ee78dbaec117dbbc90b9ffe4db00)
> shows it in its window.

A resize builds the backbuffer anew, so get the pointer again after
> 
> [fplWindowUpdate()](Window-functions#ga34a1b00f8242ccf7359f7037353aecc6)
> or
> 
> [fplPollEvent()](Window-events#ga108ef32f7257fb7f7def9104e14a30d7)
> .

> **Warning:** Do not release this memory by any means, otherwise you will corrupt heap memory!

> **See also:** [fplGetVideoBackBuffer()](#ga0881fc916d85aa12015534745b57b8d7)

<a name="gaf41b5fc7d26ecf928451589aa2287185"></a>
## fplVideoGetSurfaceMulti()

```c
fpl_common_api const fplVideoSurface * fplVideoGetSurfaceMulti ( fplWindowHandle * window)
```

Gets the video surface of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns the video surface
> 
> [fplVideoSurface](fplVideoSurface-Struct-Reference)
> , null for an unknown window, without video or when the video backend does not draw into the window.

> **Note:** The surface of an additional window has its own window handles, the OpenGL rendering context is the one of the main window.

With Vulkan every window has its own surface (VkSurfaceKHR) of the same instance. The surface of an additional window is destroyed with the window, so destroy the swap chain of the window before
> 
> [fplWindowDestroy()](Window-functions-for-a-given-window#gac2e2acb7641053d6d67be81828d8d9a0)
> .

> **See also:** [fplGetVideoSurface()](#ga27e4503e1559cd73ef2db8beea30c629)

<a name="gab265265c6eb3ecebace7f031047d62a7"></a>
## fplVideoMakeCurrentMulti()

```c
fpl_common_api bool fplVideoMakeCurrentMulti ( fplWindowHandle * window)
```

Makes the rendering context current for the given window, rendering goes into that window until another window is made current.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |

> **Returns:** Returns true when the rendering goes into the window, false for an unknown window, without video or when the video backend does not draw into the window.

> **Note:** All windows share one OpenGL rendering context, so textures, buffers and shaders are available in every window. The rendering goes into the main window, until this function picks another one.

Render and flip a window before another window is made current: some drivers (Mesa) drop the back buffer of a window that is no longer current.

Destroying the window that is current makes the main window current again.

The software and the Vulkan video backend have no rendering context to switch, this function does nothing there and returns true.

<a name="ga4b515ffed6047680f146814b8e94e6a1"></a>
## fplVideoResizeBackBufferMulti()

```c
fpl_common_api bool fplVideoResizeBackBufferMulti ( fplWindowHandle * window, const uint32_t width, const uint32_t height )
```

Resizes the video backbuffer of the given window.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | window | The [fplWindowHandle](fplWindowHandle-Struct-Reference) of the window. |
| \[in\] | width | The width in pixels. |
| \[in\] | height | The height in pixels. |

> **Returns:** Returns true when the video backbuffer could be resized, false for an unknown window, without video, when the video backend has no backbuffer or the size is empty.

> **Note:** With
> 
> [fplVideoSettings::isAutoSize](fplVideoSettings-Struct-Reference#aca6ae78da02fcfa22211f4d99f7cd28a)
> the backbuffer of every window follows the size of its window by itself.

The resized backbuffer is filled with the background color of the window. An additional window keeps its backbuffer when the size does not change, and when the new one cannot be allocated.

> **See also:** [fplResizeVideoBackBuffer()](#gaae39d2ae39ba2f7e8004a87cc88c2221)
