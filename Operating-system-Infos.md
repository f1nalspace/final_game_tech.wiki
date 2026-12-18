This category contains functions for retrieving several operating system information such as version, name, etc. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplOSVersionInfos](fplOSVersionInfos-Struct-Reference)<br>Stores the version information for the operating system. [More...](fplOSVersionInfos-Struct-Reference#details) |
| struct | [fplVersionInfo](fplVersionInfo-Struct-Reference)<br>Stores version information. [More...](fplVersionInfo-Struct-Reference#details) |
| struct | [fplVersionInfo::\[struct\].version.parts](fplVersionInfo-struct-version-parts-Struct-Reference) |
| union | [fplVersionInfo::\[union\].version](fplVersionInfo-union-version-Union-Reference) |

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [FPL_MAX_VERSION_PART_LENGTH](#ga002e0665f8ca8f6b255ea4e4597159ab)<br>Maximum number of digits in a single version-number part (excluding NUL). |

### <a name="typedef-members"></a> Typedefs

| Type | Name |
|---|---|
| typedef char | [fplVersionNumberPart](#ga4aabf581cfb235d49b2b15d67befc216)\[[FPL_MAX_VERSION_PART_LENGTH](#ga002e0665f8ca8f6b255ea4e4597159ab)+1\]<br>A type definition for mapping a part of a version number. |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplOSGetVersionInfos](#ga9987ace368c24cef1720ea68d422dd53) ([fplOSVersionInfos](fplOSVersionInfos-Struct-Reference) \*outInfos)<br>Gets version information from the operating system. |

<a name="details"></a>
## Detailed Description

This category contains functions for retrieving several operating system information such as version, name, etc.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="ga002e0665f8ca8f6b255ea4e4597159ab"></a>
## FPL_MAX_VERSION_PART_LENGTH

```c
#define FPL_MAX_VERSION_PART_LENGTH
```

Maximum number of digits in a single version-number part (excluding NUL).

Definition at line [6050](final-platform-layer-h#l06050) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-typedef-members"></a>
## Typedef Documentation

<a name="ga4aabf581cfb235d49b2b15d67befc216"></a>
## fplVersionNumberPart

```c
typedef char fplVersionNumberPart[FPL_MAX_VERSION_PART_LENGTH+1]
```

A type definition for mapping a part of a version number.

Definition at line [6056](final-platform-layer-h#l06056) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga9987ace368c24cef1720ea68d422dd53"></a>
## fplOSGetVersionInfos()

```c
fpl_platform_api bool fplOSGetVersionInfos ( fplOSVersionInfos * outInfos)
```

Gets version information from the operating system.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outInfos | Reference to the target structure [fplOSVersionInfos](fplOSVersionInfos-Struct-Reference). |

> **Returns:** Returns true when the information could be retrieved, false otherwise.

> **Note:** This may be called without initializing the platform.

> **See also:** [Query OS Version, Kernel, Distribution etc.](Query-Platform-OS-information#section_category_platform_os_version)
