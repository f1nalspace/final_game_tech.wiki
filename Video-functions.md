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
| <a name="ga19b956f108b9647b293a6366b0d8b63f"></a> [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | **fplVideoFlip** (void)<br>Forces the window to be redrawn or to swap the back/front buffer. |

<a name="details"></a>
## Detailed Description

This category contains functions for retrieving or resizing the video buffer.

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
