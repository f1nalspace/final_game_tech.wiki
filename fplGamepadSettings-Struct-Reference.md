Stores the settings for controlling how gamepads are handled. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint32_t | [detectionFrequency](#ad27ec229a48f0272cd8eeab4df562fcf)<br>Frequency in ms for detecting new or removed gamepads (Default: 1000). |
| [fpl_gamepad_mapping_resolver_callback](Settings-Configurations#ga48f84bbce02ab3aa1e3f9d9a6a8db571) \* | [mappingResolver](#a1db4548f58cb5c377a0164b8c648d3be)<br>Optional resolver invoked once per raw-HID controller connect to install a custom mapping (Default: fpl_null). |
| void \* | [mappingResolverUserData](#ab6ed717ea3ee06db25467dbdf4a328c7)<br>Opaque user pointer forwarded to [mappingResolver](#a1db4548f58cb5c377a0164b8c648d3be) (Default: fpl_null). |
| uint32_t | [updateFrequency](#a86af9655aa2b7a451a7364ca19298431)<br>Frequency in ms for updating states of connected gamepads (Default: 0, 0 = As fast as possible). |

<a name="details"></a>
## Detailed Description

Stores the settings for controlling how gamepads are handled.

Definition at line [7372](final-platform-layer-h#l07372) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ad27ec229a48f0272cd8eeab4df562fcf"></a>
## detectionFrequency

```c
uint32_t fplGamepadSettings::detectionFrequency
```

Frequency in ms for detecting new or removed gamepads (Default: 1000).

Definition at line [7374](final-platform-layer-h#l07374) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a1db4548f58cb5c377a0164b8c648d3be"></a>
## mappingResolver

```c
fpl_gamepad_mapping_resolver_callback* fplGamepadSettings::mappingResolver
```

Optional resolver invoked once per raw-HID controller connect to install a custom mapping (Default: fpl_null).

Definition at line [7378](final-platform-layer-h#l07378) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ab6ed717ea3ee06db25467dbdf4a328c7"></a>
## mappingResolverUserData

```c
void* fplGamepadSettings::mappingResolverUserData
```

Opaque user pointer forwarded to [mappingResolver](#a1db4548f58cb5c377a0164b8c648d3be) (Default: fpl_null).

Definition at line [7380](final-platform-layer-h#l07380) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a86af9655aa2b7a451a7364ca19298431"></a>
## updateFrequency

```c
uint32_t fplGamepadSettings::updateFrequency
```

Frequency in ms for updating states of connected gamepads (Default: 0, 0 = As fast as possible).

Definition at line [7376](final-platform-layer-h#l07376) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
