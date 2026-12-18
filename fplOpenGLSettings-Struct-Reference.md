Stores OpenGL video settings. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplOpenGLCompatibilityFlags](Settings-Configurations#ga72169556d1dcb4c1c13928344c65ea38) | [compatibilityFlags](#ac37a92532cf011b2b3643e39c19da29c)<br>Compatibility flags. |
| [fplOpenGLContextFlags](Settings-Configurations#ga70a1ac20c4e2553f8861f84626201595) | [contextFlags](#a7bfa83fc5f06cfbaea1af630f780a03c)<br>Context flags of the desired version and of every fallback version, see [fplOpenGLContextFlags](Settings-Configurations#ga70a1ac20c4e2553f8861f84626201595). |
| uint32_t | [fallbackVersionCount](#a5795f2e3237eb70d5db748b4e98af729)<br>Number of used entries in fallbackVersions, zero tries the desired version only. |
| [fplOpenGLVersion](fplOpenGLVersion-Struct-Reference) | [fallbackVersions](#a36862e72e7c618c8114c948ba87fe010) \[[FPL_MAX_OPENGL_FALLBACK_VERSION_COUNT](Settings-Configurations#gaf4cb90328d76d2d74de52f92eed8cae3)\]<br>Versions that are tried one after another when the desired version fails, before the legacy fallback. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isLegacyFallbackDisabled](#a81c090251d04f66de614182128354ccc)<br>The initialization fails instead of keeping a legacy context, when no modern context could be created. |
| const char \* | [libraryFile](#a1a29cd260c92d614ae3082e197d0449b)<br>Custom OpenGL driver library file name/path (null = Default OpenGL library). |
| uint32_t | [majorVersion](#abb63768dc9abb753ef28e10681909533)<br>Desired major version. |
| uint32_t | [minorVersion](#a149c7a8da6e59acd5210a892065a8fc1)<br>Desired minor version. |
| uint8_t | [multiSamplingCount](#a6d19323c7d78d989f973110875754baf)<br>Multisampling count. |

<a name="details"></a>
## Detailed Description

Stores OpenGL video settings.

Definition at line [6524](final-platform-layer-h#l06524) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ac37a92532cf011b2b3643e39c19da29c"></a>
## compatibilityFlags

```c
fplOpenGLCompatibilityFlags fplOpenGLSettings::compatibilityFlags
```

Compatibility flags.

Definition at line [6528](final-platform-layer-h#l06528) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a7bfa83fc5f06cfbaea1af630f780a03c"></a>
## contextFlags

```c
fplOpenGLContextFlags fplOpenGLSettings::contextFlags
```

Context flags of the desired version and of every fallback version, see [fplOpenGLContextFlags](Settings-Configurations#ga70a1ac20c4e2553f8861f84626201595).

Definition at line [6534](final-platform-layer-h#l06534) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a5795f2e3237eb70d5db748b4e98af729"></a>
## fallbackVersionCount

```c
uint32_t fplOpenGLSettings::fallbackVersionCount
```

Number of used entries in fallbackVersions, zero tries the desired version only.

Definition at line [6538](final-platform-layer-h#l06538) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a36862e72e7c618c8114c948ba87fe010"></a>
## fallbackVersions

```c
fplOpenGLVersion fplOpenGLSettings::fallbackVersions[FPL_MAX_OPENGL_FALLBACK_VERSION_COUNT]
```

Versions that are tried one after another when the desired version fails, before the legacy fallback.

Definition at line [6536](final-platform-layer-h#l06536) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a81c090251d04f66de614182128354ccc"></a>
## isLegacyFallbackDisabled

```c
fpl_b32 fplOpenGLSettings::isLegacyFallbackDisabled
```

The initialization fails instead of keeping a legacy context, when no modern context could be created.

Definition at line [6540](final-platform-layer-h#l06540) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a1a29cd260c92d614ae3082e197d0449b"></a>
## libraryFile

```c
const char* fplOpenGLSettings::libraryFile
```

Custom OpenGL driver library file name/path (null = Default OpenGL library).

Definition at line [6526](final-platform-layer-h#l06526) of file [final_platform_layer.h](final-platform-layer-h).

<a name="abb63768dc9abb753ef28e10681909533"></a>
## majorVersion

```c
uint32_t fplOpenGLSettings::majorVersion
```

Desired major version.

Definition at line [6530](final-platform-layer-h#l06530) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a149c7a8da6e59acd5210a892065a8fc1"></a>
## minorVersion

```c
uint32_t fplOpenGLSettings::minorVersion
```

Desired minor version.

Definition at line [6532](final-platform-layer-h#l06532) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a6d19323c7d78d989f973110875754baf"></a>
## multiSamplingCount

```c
uint8_t fplOpenGLSettings::multiSamplingCount
```

Multisampling count.

Definition at line [6542](final-platform-layer-h#l06542) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
