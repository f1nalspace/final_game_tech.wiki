# fplGamepadInputBinding Struct Reference

Describes the raw input source bound to one logical FPL gamepad button or axis slot. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| bool | [axisInverted](#a1ace638b7b05d22b6a70acf58e7c24e7)<br>True when an axis source is read with its sign inverted (SDL ~ suffix). |
| [fplGamepadAxisSign](group___input#gaa3b1d35a99b2ecc4c4e482fb68799ddb) | [axisSign](#a6f525feeab811e806c75161df581e02c)<br>Half-axis selector for axis sources. |
| uint32_t | [hatMask](#a8aefef89e38f8b0d4b43363ca63373f1)<br>Hat bitmask (1=up, 2=right, 4=down, 8=left). Only used when [type](#a0f878e5c2fcedadfdf28c33e5c87c02e) is [fplGamepadInputType_Hat](group___input#gga2696ac91c539fbe3eb1ae1d76a051e1ca6ad15cd25bba6a73b00b46031a4bdbc3). |
| uint32_t | [index](#a8d3a13586fbc2227f2edebb312341dd5)<br>Index of the button, axis or hat in the raw device input. |
| [fplGamepadInputType](group___input#ga2696ac91c539fbe3eb1ae1d76a051e1c) | [type](#a0f878e5c2fcedadfdf28c33e5c87c02e)<br>Source kind. [fplGamepadInputType_None](group___input#gga2696ac91c539fbe3eb1ae1d76a051e1caf6ad486021fb65bc60ece9b9f463b50e) means the slot is unbound. |

<a name="details"></a>
## Detailed Description

Describes the raw input source bound to one logical FPL gamepad button or axis slot.

Definition at line [9394](final__platform__layer_8h_source#l09394) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a1ace638b7b05d22b6a70acf58e7c24e7"></a>
## axisInverted

```c
bool fplGamepadInputBinding::axisInverted
```

True when an axis source is read with its sign inverted (SDL ~ suffix).

Definition at line [9404](final__platform__layer_8h_source#l09404) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a6f525feeab811e806c75161df581e02c"></a>
## axisSign

```c
fplGamepadAxisSign fplGamepadInputBinding::axisSign
```

Half-axis selector for axis sources.

Definition at line [9402](final__platform__layer_8h_source#l09402) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a8aefef89e38f8b0d4b43363ca63373f1"></a>
## hatMask

```c
uint32_t fplGamepadInputBinding::hatMask
```

Hat bitmask (1=up, 2=right, 4=down, 8=left). Only used when [type](#a0f878e5c2fcedadfdf28c33e5c87c02e) is [fplGamepadInputType_Hat](group___input#gga2696ac91c539fbe3eb1ae1d76a051e1ca6ad15cd25bba6a73b00b46031a4bdbc3).

Definition at line [9400](final__platform__layer_8h_source#l09400) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a8d3a13586fbc2227f2edebb312341dd5"></a>
## index

```c
uint32_t fplGamepadInputBinding::index
```

Index of the button, axis or hat in the raw device input.

Definition at line [9398](final__platform__layer_8h_source#l09398) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a0f878e5c2fcedadfdf28c33e5c87c02e"></a>
## type

```c
fplGamepadInputType fplGamepadInputBinding::type
```

Source kind. [fplGamepadInputType_None](group___input#gga2696ac91c539fbe3eb1ae1d76a051e1caf6ad486021fb65bc60ece9b9f463b50e) means the slot is unbound.

Definition at line [9396](final__platform__layer_8h_source#l09396) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
