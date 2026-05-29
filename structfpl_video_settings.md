# fplVideoSettings Struct Reference

Stores video settings such as backend, v-sync, API-settings, etc. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplVideoBackendType](group___settings#gacb041e380f4f8521a249aa9f4ef3e927) | [backend](#a78affe246b3287731225e801237cc25d)<br>Video backend type. |
| [fplGraphicsApiSettings](structfpl_graphics_api_settings) | [graphics](#ae77b3c5ed576381ed58bf5f34a1f09b8)<br>Graphics API settings. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isAutoSize](#aca6ae78da02fcfa22211f4d99f7cd28a)<br>Is backbuffer automatically resized. Usable only for software rendering! |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isVSync](#acad8f18965664f22a462a3f4b2e836e7)<br>Is vertical synchronization enabled. Usable only for hardware rendering! |

<a name="details"></a>
## Detailed Description

Stores video settings such as backend, v-sync, API-settings, etc.

Definition at line [6002](final__platform__layer_8h_source#l06002) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a78affe246b3287731225e801237cc25d"></a>
## backend

```c
fplVideoBackendType fplVideoSettings::backend
```

Video backend type.

Definition at line [6006](final__platform__layer_8h_source#l06006) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ae77b3c5ed576381ed58bf5f34a1f09b8"></a>
## graphics

```c
fplGraphicsApiSettings fplVideoSettings::graphics
```

Graphics API settings.

Definition at line [6004](final__platform__layer_8h_source#l06004) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aca6ae78da02fcfa22211f4d99f7cd28a"></a>
## isAutoSize

```c
fpl_b32 fplVideoSettings::isAutoSize
```

Is backbuffer automatically resized. Usable only for software rendering!

Definition at line [6010](final__platform__layer_8h_source#l06010) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="acad8f18965664f22a462a3f4b2e836e7"></a>
## isVSync

```c
fpl_b32 fplVideoSettings::isVSync
```

Is vertical synchronization enabled. Usable only for hardware rendering!

Definition at line [6008](final__platform__layer_8h_source#l06008) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
