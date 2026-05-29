# fplVersionInfo Struct Reference

Stores version information. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| char | [fullName](#aea56b53f4a17ca377ce9dcc1c8158d68) \[[FPL_MAX_NAME_LENGTH](group___constants#ga4cf691631ae5a1194af899af9a131918)\]<br>Full name. |
| <a name="a33101e490d802ddab4b543da93399076"></a> union { |  |
| struct { |  |
| [fplVersionNumberPart](group___platform_o_s#ga4aabf581cfb235d49b2b15d67befc216) [build](#a3d4e0878b54c8e1fb7877dcf5f759029) | <br>Build version. [More...](#a3d4e0878b54c8e1fb7877dcf5f759029) |
| [fplVersionNumberPart](group___platform_o_s#ga4aabf581cfb235d49b2b15d67befc216) [fix](#a2dc700e6ac62fa02182a62c3dfcc7a2e) | <br>Fix version. [More...](#a2dc700e6ac62fa02182a62c3dfcc7a2e) |
| [fplVersionNumberPart](group___platform_o_s#ga4aabf581cfb235d49b2b15d67befc216) [major](#a53808f4bc9197822741591b11e7f159b) | <br>Major version. [More...](#a53808f4bc9197822741591b11e7f159b) |
| [fplVersionNumberPart](group___platform_o_s#ga4aabf581cfb235d49b2b15d67befc216) [minor](#a838842b749ea8fedb95e627339736d1b) | <br>Minor version. [More...](#a838842b749ea8fedb95e627339736d1b) |
| } **parts** | <br>The version parts. |
| [fplVersionNumberPart](group___platform_o_s#ga4aabf581cfb235d49b2b15d67befc216) [values](#a47693d622239aed8fe6e2ec3f31d20bc) \[4\] | <br>Version number parts. [More...](#a47693d622239aed8fe6e2ec3f31d20bc) |
| } | **version**<br>Full version. |

<a name="details"></a>
## Detailed Description

Stores version information.

Definition at line [5468](final__platform__layer_8h_source#l05468) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a3d4e0878b54c8e1fb7877dcf5f759029"></a>
## build

```c
fplVersionNumberPart fplVersionInfo::build
```

Build version.

Definition at line [5482](final__platform__layer_8h_source#l05482) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a2dc700e6ac62fa02182a62c3dfcc7a2e"></a>
## fix

```c
fplVersionNumberPart fplVersionInfo::fix
```

Fix version.

Definition at line [5480](final__platform__layer_8h_source#l05480) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aea56b53f4a17ca377ce9dcc1c8158d68"></a>
## fullName

```c
char fplVersionInfo::fullName[FPL_MAX_NAME_LENGTH]
```

Full name.

Definition at line [5470](final__platform__layer_8h_source#l05470) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a53808f4bc9197822741591b11e7f159b"></a>
## major

```c
fplVersionNumberPart fplVersionInfo::major
```

Major version.

Definition at line [5476](final__platform__layer_8h_source#l05476) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a838842b749ea8fedb95e627339736d1b"></a>
## minor

```c
fplVersionNumberPart fplVersionInfo::minor
```

Minor version.

Definition at line [5478](final__platform__layer_8h_source#l05478) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a47693d622239aed8fe6e2ec3f31d20bc"></a>
## values

```c
fplVersionNumberPart fplVersionInfo::values[4]
```

Version number parts.

Definition at line [5485](final__platform__layer_8h_source#l05485) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
