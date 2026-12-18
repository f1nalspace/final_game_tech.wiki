Describes the raw input source bound to one logical FPL gamepad button or axis slot. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| bool | [axisInverted](#a1ace638b7b05d22b6a70acf58e7c24e7)<br>True when an axis source is read with its sign inverted (SDL ~ suffix). |
| [fplGamepadAxisSign](Input-types-and-functions#gaa3b1d35a99b2ecc4c4e482fb68799ddb) | [axisSign](#a6f525feeab811e806c75161df581e02c)<br>Half-axis selector for axis sources. |
| uint32_t | [hatMask](#a8aefef89e38f8b0d4b43363ca63373f1)<br>Hat bitmask (1=up, 2=right, 4=down, 8=left). Only used when [type](#a0f878e5c2fcedadfdf28c33e5c87c02e) is [fplGamepadInputType_Hat](Input-types-and-functions#gga2696ac91c539fbe3eb1ae1d76a051e1ca6ad15cd25bba6a73b00b46031a4bdbc3). |
| uint32_t | [index](#a8d3a13586fbc2227f2edebb312341dd5)<br>Index of the button, axis or hat in the raw device input. |
| [fplGamepadInputType](Input-types-and-functions#ga2696ac91c539fbe3eb1ae1d76a051e1c) | [type](#a0f878e5c2fcedadfdf28c33e5c87c02e)<br>Source kind. [fplGamepadInputType_None](Input-types-and-functions#gga2696ac91c539fbe3eb1ae1d76a051e1caf6ad486021fb65bc60ece9b9f463b50e) means the slot is unbound. |

<a name="details"></a>
## Detailed Description

Describes the raw input source bound to one logical FPL gamepad button or axis slot.

Definition at line [10538](final-platform-layer-h#l10538) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a1ace638b7b05d22b6a70acf58e7c24e7"></a>
## axisInverted

```c
bool fplGamepadInputBinding::axisInverted
```

True when an axis source is read with its sign inverted (SDL ~ suffix).

Definition at line [10548](final-platform-layer-h#l10548) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a6f525feeab811e806c75161df581e02c"></a>
## axisSign

```c
fplGamepadAxisSign fplGamepadInputBinding::axisSign
```

Half-axis selector for axis sources.

Definition at line [10546](final-platform-layer-h#l10546) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a8aefef89e38f8b0d4b43363ca63373f1"></a>
## hatMask

```c
uint32_t fplGamepadInputBinding::hatMask
```

Hat bitmask (1=up, 2=right, 4=down, 8=left). Only used when [type](#a0f878e5c2fcedadfdf28c33e5c87c02e) is [fplGamepadInputType_Hat](Input-types-and-functions#gga2696ac91c539fbe3eb1ae1d76a051e1ca6ad15cd25bba6a73b00b46031a4bdbc3).

Definition at line [10544](final-platform-layer-h#l10544) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a8d3a13586fbc2227f2edebb312341dd5"></a>
## index

```c
uint32_t fplGamepadInputBinding::index
```

Index of the button, axis or hat in the raw device input.

Definition at line [10542](final-platform-layer-h#l10542) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a0f878e5c2fcedadfdf28c33e5c87c02e"></a>
## type

```c
fplGamepadInputType fplGamepadInputBinding::type
```

Source kind. [fplGamepadInputType_None](Input-types-and-functions#gga2696ac91c539fbe3eb1ae1d76a051e1caf6ad486021fb65bc60ece9b9f463b50e) means the slot is unbound.

Definition at line [10540](final-platform-layer-h#l10540) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
