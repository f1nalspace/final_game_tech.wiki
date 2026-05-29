# fplGamepadSettings Struct Reference

Stores the settings for controlling how gamepads are handled. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint32_t | [detectionFrequency](#ad27ec229a48f0272cd8eeab4df562fcf)<br>Frequency in ms for detecting new or removed gamepads (Default: 1000). |
| [fpl_gamepad_mapping_resolver_callback](group___settings#ga48f84bbce02ab3aa1e3f9d9a6a8db571) \* | [mappingResolver](#a1db4548f58cb5c377a0164b8c648d3be)<br>Optional resolver invoked once per raw-HID controller connect to install a custom mapping (Default: fpl_null). |
| void \* | [mappingResolverUserData](#ab6ed717ea3ee06db25467dbdf4a328c7)<br>Opaque user pointer forwarded to [mappingResolver](#a1db4548f58cb5c377a0164b8c648d3be) (Default: fpl_null). |
| uint32_t | [updateFrequency](#a86af9655aa2b7a451a7364ca19298431)<br>Frequency in ms for updating states of connected gamepads (Default: 0, 0 = As fast as possible). |

<a name="details"></a>
## Detailed Description

Stores the settings for controlling how gamepads are handled.

Definition at line [6689](final__platform__layer_8h_source#l06689) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ad27ec229a48f0272cd8eeab4df562fcf"></a>
## detectionFrequency

```c
uint32_t fplGamepadSettings::detectionFrequency
```

Frequency in ms for detecting new or removed gamepads (Default: 1000).

Definition at line [6691](final__platform__layer_8h_source#l06691) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a1db4548f58cb5c377a0164b8c648d3be"></a>
## mappingResolver

```c
fpl_gamepad_mapping_resolver_callback* fplGamepadSettings::mappingResolver
```

Optional resolver invoked once per raw-HID controller connect to install a custom mapping (Default: fpl_null).

Definition at line [6695](final__platform__layer_8h_source#l06695) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ab6ed717ea3ee06db25467dbdf4a328c7"></a>
## mappingResolverUserData

```c
void* fplGamepadSettings::mappingResolverUserData
```

Opaque user pointer forwarded to [mappingResolver](#a1db4548f58cb5c377a0164b8c648d3be) (Default: fpl_null).

Definition at line [6697](final__platform__layer_8h_source#l06697) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a86af9655aa2b7a451a7364ca19298431"></a>
## updateFrequency

```c
uint32_t fplGamepadSettings::updateFrequency
```

Frequency in ms for updating states of connected gamepads (Default: 0, 0 = As fast as possible).

Definition at line [6693](final__platform__layer_8h_source#l06693) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
