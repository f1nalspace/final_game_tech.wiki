# fplVideoSurface Struct Reference

Stores the surface properties for the active video backend. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| int | [dummy](#a19919fe530ab4948e2b84f234b8f2cbd)<br>Padding field that prevents the union from being empty. |
| [fplVideoSurfaceOpenGL](structfpl_video_surface_open_g_l) | [opengl](#afb0fd97ba7e18cebe281b2cfebdb1ce6)<br>The OpenGL surface properties. |
| [fplVideoSurfaceVulkan](structfpl_video_surface_vulkan) | [vulkan](#aa141ecae36b450e7a261b20580950439)<br>The Vulkan surface properties. |
| [fplVideoWindow](unionfpl_video_window) | [window](#a90b0f398e05d538c2ba4cb7d5fe4c497)<br>The video window. |

<a name="details"></a>
## Detailed Description

Stores the surface properties for the active video backend.

Definition at line [10323](final__platform__layer_8h_source#l10323) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a19919fe530ab4948e2b84f234b8f2cbd"></a>
## dummy

```c
int fplVideoSurface::dummy
```

Padding field that prevents the union from being empty.

Definition at line [10338](final__platform__layer_8h_source#l10338) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="afb0fd97ba7e18cebe281b2cfebdb1ce6"></a>
## opengl

```c
fplVideoSurfaceOpenGL fplVideoSurface::opengl
```

The OpenGL surface properties.

Definition at line [10334](final__platform__layer_8h_source#l10334) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aa141ecae36b450e7a261b20580950439"></a>
## vulkan

```c
fplVideoSurfaceVulkan fplVideoSurface::vulkan
```

The Vulkan surface properties.

Definition at line [10329](final__platform__layer_8h_source#l10329) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a90b0f398e05d538c2ba4cb7d5fe4c497"></a>
## window

```c
fplVideoWindow fplVideoSurface::window
```

The video window.

Definition at line [10325](final__platform__layer_8h_source#l10325) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
