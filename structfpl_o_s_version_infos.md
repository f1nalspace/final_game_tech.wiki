# fplOSVersionInfos Struct Reference

Stores the version information for the operating system. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| char | [distributionName](#a909bf0c47825b038232573bf0d94aac1) \[[FPL_MAX_NAME_LENGTH](group___constants#ga4cf691631ae5a1194af899af9a131918)\]<br>Name of the distribution (may be empty). |
| [fplVersionInfo](structfpl_version_info) | [distributionVersion](#a9bcf7ba55a4b2645c240d94dc18a6e04)<br>Version of the distribution (may be empty). |
| char | [osName](#a907a844931cf422df5933ad6194b3566) \[[FPL_MAX_NAME_LENGTH](group___constants#ga4cf691631ae5a1194af899af9a131918)\]<br>Name of the operating system. |
| [fplVersionInfo](structfpl_version_info) | [osVersion](#a95a31aa850efbf5ccda9cad65b62458a)<br>Version of the operating system. |

<a name="details"></a>
## Detailed Description

Stores the version information for the operating system.

Definition at line [5493](final__platform__layer_8h_source#l05493) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a909bf0c47825b038232573bf0d94aac1"></a>
## distributionName

```c
char fplOSVersionInfos::distributionName[FPL_MAX_NAME_LENGTH]
```

Name of the distribution (may be empty).

Definition at line [5497](final__platform__layer_8h_source#l05497) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a9bcf7ba55a4b2645c240d94dc18a6e04"></a>
## distributionVersion

```c
fplVersionInfo fplOSVersionInfos::distributionVersion
```

Version of the distribution (may be empty).

Definition at line [5501](final__platform__layer_8h_source#l05501) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a907a844931cf422df5933ad6194b3566"></a>
## osName

```c
char fplOSVersionInfos::osName[FPL_MAX_NAME_LENGTH]
```

Name of the operating system.

Definition at line [5495](final__platform__layer_8h_source#l05495) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a95a31aa850efbf5ccda9cad65b62458a"></a>
## osVersion

```c
fplVersionInfo fplOSVersionInfos::osVersion
```

Version of the operating system.

Definition at line [5499](final__platform__layer_8h_source#l05499) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
