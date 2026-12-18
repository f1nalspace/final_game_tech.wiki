Stores an OpenGL version together with its profile, an entry of [fplOpenGLSettings::fallbackVersions](fplOpenGLSettings-Struct-Reference#a36862e72e7c618c8114c948ba87fe010). [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplOpenGLCompatibilityFlags](Settings-Configurations#ga72169556d1dcb4c1c13928344c65ea38) | [compatibilityFlags](#a55117ebeb4f04ec03358393748b909da)<br>Compatibility flags, [fplOpenGLCompatibilityFlags_Core](Settings-Configurations#gga72169556d1dcb4c1c13928344c65ea38a9fec95849289b0a1a4df9e5b6e5f8fb5) or [fplOpenGLCompatibilityFlags_Compatibility](Settings-Configurations#gga72169556d1dcb4c1c13928344c65ea38adf4f820b23f39ba792f72dd5f3f04a7e), optionally with [fplOpenGLCompatibilityFlags_Forward](Settings-Configurations#gga72169556d1dcb4c1c13928344c65ea38ad2e94c64a95160ca8cefe9785f3b973f). |
| uint32_t | [majorVersion](#a06d31b35442290a35a6e601df728c896)<br>Major version, 3 or higher. |
| uint32_t | [minorVersion](#af3be5cf3d97dd4adeb54f1f02df2b8e8)<br>Minor version. |

<a name="details"></a>
## Detailed Description

Stores an OpenGL version together with its profile, an entry of [fplOpenGLSettings::fallbackVersions](fplOpenGLSettings-Struct-Reference#a36862e72e7c618c8114c948ba87fe010).

Definition at line [6511](final-platform-layer-h#l06511) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a55117ebeb4f04ec03358393748b909da"></a>
## compatibilityFlags

```c
fplOpenGLCompatibilityFlags fplOpenGLVersion::compatibilityFlags
```

Compatibility flags, [fplOpenGLCompatibilityFlags_Core](Settings-Configurations#gga72169556d1dcb4c1c13928344c65ea38a9fec95849289b0a1a4df9e5b6e5f8fb5) or [fplOpenGLCompatibilityFlags_Compatibility](Settings-Configurations#gga72169556d1dcb4c1c13928344c65ea38adf4f820b23f39ba792f72dd5f3f04a7e), optionally with [fplOpenGLCompatibilityFlags_Forward](Settings-Configurations#gga72169556d1dcb4c1c13928344c65ea38ad2e94c64a95160ca8cefe9785f3b973f).

Definition at line [6513](final-platform-layer-h#l06513) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a06d31b35442290a35a6e601df728c896"></a>
## majorVersion

```c
uint32_t fplOpenGLVersion::majorVersion
```

Major version, 3 or higher.

Definition at line [6515](final-platform-layer-h#l06515) of file [final_platform_layer.h](final-platform-layer-h).

<a name="af3be5cf3d97dd4adeb54f1f02df2b8e8"></a>
## minorVersion

```c
uint32_t fplOpenGLVersion::minorVersion
```

Minor version.

Definition at line [6517](final-platform-layer-h#l06517) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
