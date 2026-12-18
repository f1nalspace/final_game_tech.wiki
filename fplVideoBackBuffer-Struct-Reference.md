A structure containing video backbuffer properties. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint32_t | [height](#a591ba54978d31fab913181e82ac9314a)<br>The height of the backbuffer in pixels. Do not modify, it will be set automatically. |
| size_t | [lineWidth](#a791659e290749dff8832e013f169388f)<br>The width of one line in bytes. Do not modify, it will be set automatically. |
| [fplVideoRect](fplVideoRect-Struct-Reference) | [outputRect](#a2cdfb547892b1922103ecc4badc177f8)<br>The output rectangle for displaying the backbuffer (Size may not match backbuffer size!). |
| uint32_t \* | [pixels](#a0da0b36e81ef2f07b1bdb15d3db3d889)<br>The 32-bit pixel top-down array, format: 0xAABBGGRR. Do not modify before WindowUpdate. |
| size_t | [pixelStride](#a3056418e2d3496d1c0abe53036dfeba7)<br>The size of one entire pixel with all 4 components in bytes. Do not modify, it will be set automatically. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [useOutputRect](#ae6fbf7420942138ff72778d66200b025)<br>Set this to true to actually use the output rectangle. |
| uint32_t | [width](#a8d10621c80c1a115a951814eacadeb24)<br>The width of the backbuffer in pixels. Do not modify, it will be set automatically. |

<a name="details"></a>
## Detailed Description

A structure containing video backbuffer properties.

Definition at line [11795](final-platform-layer-h#l11795) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a591ba54978d31fab913181e82ac9314a"></a>
## height

```c
uint32_t fplVideoBackBuffer::height
```

The height of the backbuffer in pixels. Do not modify, it will be set automatically.

Definition at line [11801](final-platform-layer-h#l11801) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a791659e290749dff8832e013f169388f"></a>
## lineWidth

```c
size_t fplVideoBackBuffer::lineWidth
```

The width of one line in bytes. Do not modify, it will be set automatically.

Definition at line [11805](final-platform-layer-h#l11805) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a2cdfb547892b1922103ecc4badc177f8"></a>
## outputRect

```c
fplVideoRect fplVideoBackBuffer::outputRect
```

The output rectangle for displaying the backbuffer (Size may not match backbuffer size!).

Definition at line [11807](final-platform-layer-h#l11807) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a0da0b36e81ef2f07b1bdb15d3db3d889"></a>
## pixels

```c
uint32_t* fplVideoBackBuffer::pixels
```

The 32-bit pixel top-down array, format: 0xAABBGGRR. Do not modify before WindowUpdate.

Definition at line [11797](final-platform-layer-h#l11797) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a3056418e2d3496d1c0abe53036dfeba7"></a>
## pixelStride

```c
size_t fplVideoBackBuffer::pixelStride
```

The size of one entire pixel with all 4 components in bytes. Do not modify, it will be set automatically.

Definition at line [11803](final-platform-layer-h#l11803) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ae6fbf7420942138ff72778d66200b025"></a>
## useOutputRect

```c
fpl_b32 fplVideoBackBuffer::useOutputRect
```

Set this to true to actually use the output rectangle.

Definition at line [11809](final-platform-layer-h#l11809) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a8d10621c80c1a115a951814eacadeb24"></a>
## width

```c
uint32_t fplVideoBackBuffer::width
```

The width of the backbuffer in pixels. Do not modify, it will be set automatically.

Definition at line [11799](final-platform-layer-h#l11799) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
