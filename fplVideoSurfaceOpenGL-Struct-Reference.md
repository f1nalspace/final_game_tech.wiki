Stores the surface properties for the OpenGL video backend. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplOpenGLContextFlags](Settings-Configurations#ga70a1ac20c4e2553f8861f84626201595) | [contextFlags](#af03e03e1a481bf79357feed21d1d83ca)<br>The context flags the rendering context was requested with, a flag the driver does not support is missing. |
| void \* | [renderingContext](#a76d7e96fb7eea50777d84198b56c6421)<br>The OpenGL rendering context (HGLRC or XRC). |
| int32_t | [versionIndex](#a48f456017789d30f4c7f623a0ab33533)<br>The version that created the rendering context: 0 is the desired version of [fplOpenGLSettings](fplOpenGLSettings-Struct-Reference) (also a requested legacy context), 1 or higher is [fplOpenGLSettings.fallbackVersions](fplOpenGLSettings-Struct-Reference#a36862e72e7c618c8114c948ba87fe010)\[versionIndex - 1\], [FPL_OPENGL_VERSION_INDEX_LEGACY_FALLBACK](Video-functions#ga5a334ffe4eb2c4fe8de172474a00fc06) is the legacy fallback. |

<a name="details"></a>
## Detailed Description

Stores the surface properties for the OpenGL video backend.

Definition at line [11833](final-platform-layer-h#l11833) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="af03e03e1a481bf79357feed21d1d83ca"></a>
## contextFlags

```c
fplOpenGLContextFlags fplVideoSurfaceOpenGL::contextFlags
```

The context flags the rendering context was requested with, a flag the driver does not support is missing.

Definition at line [11839](final-platform-layer-h#l11839) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a76d7e96fb7eea50777d84198b56c6421"></a>
## renderingContext

```c
void* fplVideoSurfaceOpenGL::renderingContext
```

The OpenGL rendering context (HGLRC or XRC).

Definition at line [11835](final-platform-layer-h#l11835) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a48f456017789d30f4c7f623a0ab33533"></a>
## versionIndex

```c
int32_t fplVideoSurfaceOpenGL::versionIndex
```

The version that created the rendering context: 0 is the desired version of [fplOpenGLSettings](fplOpenGLSettings-Struct-Reference) (also a requested legacy context), 1 or higher is [fplOpenGLSettings.fallbackVersions](fplOpenGLSettings-Struct-Reference#a36862e72e7c618c8114c948ba87fe010)\[versionIndex - 1\], [FPL_OPENGL_VERSION_INDEX_LEGACY_FALLBACK](Video-functions#ga5a334ffe4eb2c4fe8de172474a00fc06) is the legacy fallback.

Definition at line [11837](final-platform-layer-h#l11837) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
