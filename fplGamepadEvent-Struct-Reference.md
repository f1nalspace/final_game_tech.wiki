A structure containing gamepad event data (Type, Device, State, etc.). [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint32_t | [deviceIndex](#a7c5cdbd4319e9040b14c08dd010e2eec)<br>Gamepad device index. |
| const char \* | [deviceName](#a25532a579dede5ec0079eb4e466cae85)<br>Device name of the controller. |
| [fplGamepadState](fplGamepadState-Struct-Reference) | [state](#aae77efecfab7cb2f5b4370a6210e676e)<br>Full gamepad state. |
| [fplGamepadEventType](Input-types-and-functions#gaa1c0b7da58c2ee4f065872d13b739013) | [type](#a900a7963948922f50a1da14ff514bb59)<br>Gamepad event type. |

<a name="details"></a>
## Detailed Description

A structure containing gamepad event data (Type, Device, State, etc.).

Definition at line [10471](final-platform-layer-h#l10471) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a7c5cdbd4319e9040b14c08dd010e2eec"></a>
## deviceIndex

```c
uint32_t fplGamepadEvent::deviceIndex
```

Gamepad device index.

Definition at line [10479](final-platform-layer-h#l10479) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a25532a579dede5ec0079eb4e466cae85"></a>
## deviceName

```c
const char* fplGamepadEvent::deviceName
```

Device name of the controller.

Definition at line [10475](final-platform-layer-h#l10475) of file [final_platform_layer.h](final-platform-layer-h).

<a name="aae77efecfab7cb2f5b4370a6210e676e"></a>
## state

```c
fplGamepadState fplGamepadEvent::state
```

Full gamepad state.

Definition at line [10473](final-platform-layer-h#l10473) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a900a7963948922f50a1da14ff514bb59"></a>
## type

```c
fplGamepadEventType fplGamepadEvent::type
```

Gamepad event type.

Definition at line [10477](final-platform-layer-h#l10477) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
