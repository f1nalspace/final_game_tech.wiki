# fplAudioDeviceInfo Struct Reference

Stores the name and the ID of the audio device. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplAudioDeviceID](unionfpl_audio_device_i_d) | [id](#a507410f6d2c4e516186658fb3431ade7)<br>Device ID. |
| bool | [isDefault](#a0597e0842d09c98c589e64140658a3b7)<br>A value indicating whether this is a default device or not. |
| char | [name](#aef73e9030337ae9abc7c3657974cc0f5) \[[FPL_MAX_NAME_LENGTH](group___constants#ga4cf691631ae5a1194af899af9a131918) - 1\]<br>Device name. |

<a name="details"></a>
## Detailed Description

Stores the name and the ID of the audio device.

Definition at line [6348](final__platform__layer_8h_source#l06348) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a507410f6d2c4e516186658fb3431ade7"></a>
## id

```c
fplAudioDeviceID fplAudioDeviceInfo::id
```

Device ID.

Definition at line [6354](final__platform__layer_8h_source#l06354) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a0597e0842d09c98c589e64140658a3b7"></a>
## isDefault

```c
bool fplAudioDeviceInfo::isDefault
```

A value indicating whether this is a default device or not.

Definition at line [6352](final__platform__layer_8h_source#l06352) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aef73e9030337ae9abc7c3657974cc0f5"></a>
## name

```c
char fplAudioDeviceInfo::name[FPL_MAX_NAME_LENGTH - 1]
```

Device name.

Definition at line [6350](final__platform__layer_8h_source#l06350) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
