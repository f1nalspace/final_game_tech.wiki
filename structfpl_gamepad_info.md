# fplGamepadInfo Struct Reference

Read-only description of a controller passed to a [fpl_gamepad_mapping_resolver_callback](group___settings#ga48f84bbce02ab3aa1e3f9d9a6a8db571) at connect time. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint32_t | [axisCount](#a8bf94ff1118d8e11b3bc32f25017ca9d)<br>Number of raw axes exposed by the device. |
| [fplInputBackendType](group___settings#gac79f2e90e55071ee79ac90fe8e4cf849) | [backend](#a42621b5339ed18e25d20e9b673b225e3)<br>Backend that produced this device. |
| uint32_t | [buttonCount](#a9ff67bf3c7fc095b79fda5b3ecef4f7d)<br>Number of raw buttons exposed by the device. |
| [fplGamepadGuid](group___input#ga38835b8a9bc7915e37b5f7460fe738d5) | [guid](#ac9785a940b4b8d786131d111a12947a3)<br>Raw 16-byte SDL-compatible GUID built by the backend. |
| uint32_t | [hatCount](#a769fc4d461ae1bbcb1007012d4470481)<br>Number of raw hats exposed by the device. |
| uint32_t | [index](#a7ddeb02d23b59b535d9a329cbea2799a)<br>Backend-local slot index for the controller. |
| const char \* | [name](#a5978ae67f55ca51c88b7fac41d470e70)<br>Display name of the device (UTF-8). |
| uint16_t | [productId](#a9366b81c1d12aa04b0a5b1a04b8c4b9e)<br>USB product id, or 0 when unknown. |
| uint16_t | [vendorId](#ad5f4ee1a198721279158338d8dc30834)<br>USB vendor id, or 0 when unknown. |
| uint16_t | [version](#a0663c0591d5880e234e53ffd377bae26)<br>Device version (bcdDevice), or 0 when unknown. |

<a name="details"></a>
## Detailed Description

Read-only description of a controller passed to a [fpl_gamepad_mapping_resolver_callback](group___settings#ga48f84bbce02ab3aa1e3f9d9a6a8db571) at connect time.

Definition at line [9495](final__platform__layer_8h_source#l09495) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a8bf94ff1118d8e11b3bc32f25017ca9d"></a>
## axisCount

```c
uint32_t fplGamepadInfo::axisCount
```

Number of raw axes exposed by the device.

Definition at line [9513](final__platform__layer_8h_source#l09513) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a42621b5339ed18e25d20e9b673b225e3"></a>
## backend

```c
fplInputBackendType fplGamepadInfo::backend
```

Backend that produced this device.

Definition at line [9503](final__platform__layer_8h_source#l09503) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a9ff67bf3c7fc095b79fda5b3ecef4f7d"></a>
## buttonCount

```c
uint32_t fplGamepadInfo::buttonCount
```

Number of raw buttons exposed by the device.

Definition at line [9511](final__platform__layer_8h_source#l09511) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ac9785a940b4b8d786131d111a12947a3"></a>
## guid

```c
fplGamepadGuid fplGamepadInfo::guid
```

Raw 16-byte SDL-compatible GUID built by the backend.

Definition at line [9497](final__platform__layer_8h_source#l09497) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a769fc4d461ae1bbcb1007012d4470481"></a>
## hatCount

```c
uint32_t fplGamepadInfo::hatCount
```

Number of raw hats exposed by the device.

Definition at line [9515](final__platform__layer_8h_source#l09515) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a7ddeb02d23b59b535d9a329cbea2799a"></a>
## index

```c
uint32_t fplGamepadInfo::index
```

Backend-local slot index for the controller.

Definition at line [9501](final__platform__layer_8h_source#l09501) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a5978ae67f55ca51c88b7fac41d470e70"></a>
## name

```c
const char* fplGamepadInfo::name
```

Display name of the device (UTF-8).

Definition at line [9499](final__platform__layer_8h_source#l09499) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a9366b81c1d12aa04b0a5b1a04b8c4b9e"></a>
## productId

```c
uint16_t fplGamepadInfo::productId
```

USB product id, or 0 when unknown.

Definition at line [9507](final__platform__layer_8h_source#l09507) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ad5f4ee1a198721279158338d8dc30834"></a>
## vendorId

```c
uint16_t fplGamepadInfo::vendorId
```

USB vendor id, or 0 when unknown.

Definition at line [9505](final__platform__layer_8h_source#l09505) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a0663c0591d5880e234e53ffd377bae26"></a>
## version

```c
uint16_t fplGamepadInfo::version
```

Device version (bcdDevice), or 0 when unknown.

Definition at line [9509](final__platform__layer_8h_source#l09509) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
