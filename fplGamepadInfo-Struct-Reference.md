Read-only description of a controller passed to a [fpl_gamepad_mapping_resolver_callback](Settings-Configurations#ga48f84bbce02ab3aa1e3f9d9a6a8db571) at connect time. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint32_t | [axisCount](#a8bf94ff1118d8e11b3bc32f25017ca9d)<br>Number of raw axes exposed by the device. |
| [fplInputBackendType](Settings-Configurations#gac79f2e90e55071ee79ac90fe8e4cf849) | [backend](#a42621b5339ed18e25d20e9b673b225e3)<br>Backend that produced this device. |
| uint32_t | [buttonCount](#a9ff67bf3c7fc095b79fda5b3ecef4f7d)<br>Number of raw buttons exposed by the device. |
| [fplGamepadGuid](Input-types-and-functions#ga38835b8a9bc7915e37b5f7460fe738d5) | [guid](#ac9785a940b4b8d786131d111a12947a3)<br>Raw 16-byte SDL-compatible GUID built by the backend. |
| uint32_t | [hatCount](#a769fc4d461ae1bbcb1007012d4470481)<br>Number of raw hats exposed by the device. |
| uint32_t | [index](#a7ddeb02d23b59b535d9a329cbea2799a)<br>Backend-local slot index for the controller. |
| const char \* | [name](#a5978ae67f55ca51c88b7fac41d470e70)<br>Display name of the device (UTF-8). |
| uint16_t | [productId](#a9366b81c1d12aa04b0a5b1a04b8c4b9e)<br>USB product id, or 0 when unknown. |
| uint16_t | [vendorId](#ad5f4ee1a198721279158338d8dc30834)<br>USB vendor id, or 0 when unknown. |
| uint16_t | [version](#a0663c0591d5880e234e53ffd377bae26)<br>Device version (bcdDevice), or 0 when unknown. |

<a name="details"></a>
## Detailed Description

Read-only description of a controller passed to a [fpl_gamepad_mapping_resolver_callback](Settings-Configurations#ga48f84bbce02ab3aa1e3f9d9a6a8db571) at connect time.

Definition at line [10639](final-platform-layer-h#l10639) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a8bf94ff1118d8e11b3bc32f25017ca9d"></a>
## axisCount

```c
uint32_t fplGamepadInfo::axisCount
```

Number of raw axes exposed by the device.

Definition at line [10657](final-platform-layer-h#l10657) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a42621b5339ed18e25d20e9b673b225e3"></a>
## backend

```c
fplInputBackendType fplGamepadInfo::backend
```

Backend that produced this device.

Definition at line [10647](final-platform-layer-h#l10647) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a9ff67bf3c7fc095b79fda5b3ecef4f7d"></a>
## buttonCount

```c
uint32_t fplGamepadInfo::buttonCount
```

Number of raw buttons exposed by the device.

Definition at line [10655](final-platform-layer-h#l10655) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ac9785a940b4b8d786131d111a12947a3"></a>
## guid

```c
fplGamepadGuid fplGamepadInfo::guid
```

Raw 16-byte SDL-compatible GUID built by the backend.

Definition at line [10641](final-platform-layer-h#l10641) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a769fc4d461ae1bbcb1007012d4470481"></a>
## hatCount

```c
uint32_t fplGamepadInfo::hatCount
```

Number of raw hats exposed by the device.

Definition at line [10659](final-platform-layer-h#l10659) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a7ddeb02d23b59b535d9a329cbea2799a"></a>
## index

```c
uint32_t fplGamepadInfo::index
```

Backend-local slot index for the controller.

Definition at line [10645](final-platform-layer-h#l10645) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a5978ae67f55ca51c88b7fac41d470e70"></a>
## name

```c
const char* fplGamepadInfo::name
```

Display name of the device (UTF-8).

Definition at line [10643](final-platform-layer-h#l10643) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a9366b81c1d12aa04b0a5b1a04b8c4b9e"></a>
## productId

```c
uint16_t fplGamepadInfo::productId
```

USB product id, or 0 when unknown.

Definition at line [10651](final-platform-layer-h#l10651) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ad5f4ee1a198721279158338d8dc30834"></a>
## vendorId

```c
uint16_t fplGamepadInfo::vendorId
```

USB vendor id, or 0 when unknown.

Definition at line [10649](final-platform-layer-h#l10649) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a0663c0591d5880e234e53ffd377bae26"></a>
## version

```c
uint16_t fplGamepadInfo::version
```

Device version (bcdDevice), or 0 when unknown.

Definition at line [10653](final-platform-layer-h#l10653) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
