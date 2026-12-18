Stores the name and the ID of the audio device. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplAudioDeviceID](fplAudioDeviceID-Union-Reference) | [id](#a507410f6d2c4e516186658fb3431ade7)<br>Device ID. |
| bool | [isDefault](#a0597e0842d09c98c589e64140658a3b7)<br>A value indicating whether this is a default device or not. |
| char | [name](#aef73e9030337ae9abc7c3657974cc0f5) \[[FPL_MAX_NAME_LENGTH](Constants#ga4cf691631ae5a1194af899af9a131918) - 1\]<br>Device name. |

<a name="details"></a>
## Detailed Description

Stores the name and the ID of the audio device.

Definition at line [6989](final-platform-layer-h#l06989) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a507410f6d2c4e516186658fb3431ade7"></a>
## id

```c
fplAudioDeviceID fplAudioDeviceInfo::id
```

Device ID.

Definition at line [6995](final-platform-layer-h#l06995) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a0597e0842d09c98c589e64140658a3b7"></a>
## isDefault

```c
bool fplAudioDeviceInfo::isDefault
```

A value indicating whether this is a default device or not.

Definition at line [6993](final-platform-layer-h#l06993) of file [final_platform_layer.h](final-platform-layer-h).

<a name="aef73e9030337ae9abc7c3657974cc0f5"></a>
## name

```c
char fplAudioDeviceInfo::name[FPL_MAX_NAME_LENGTH - 1]
```

Device name.

Definition at line [6991](final-platform-layer-h#l06991) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
