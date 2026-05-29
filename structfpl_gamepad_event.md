# fplGamepadEvent Struct Reference

A structure containing gamepad event data (Type, Device, State, etc.). [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint32_t | [deviceIndex](#a7c5cdbd4319e9040b14c08dd010e2eec)<br>Gamepad device index. |
| const char \* | [deviceName](#a25532a579dede5ec0079eb4e466cae85)<br>Device name of the controller. |
| [fplGamepadState](structfpl_gamepad_state) | [state](#aae77efecfab7cb2f5b4370a6210e676e)<br>Full gamepad state. |
| [fplGamepadEventType](group___input#gaa1c0b7da58c2ee4f065872d13b739013) | [type](#a900a7963948922f50a1da14ff514bb59)<br>Gamepad event type. |

<a name="details"></a>
## Detailed Description

A structure containing gamepad event data (Type, Device, State, etc.).

Definition at line [9329](final__platform__layer_8h_source#l09329) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a7c5cdbd4319e9040b14c08dd010e2eec"></a>
## deviceIndex

```c
uint32_t fplGamepadEvent::deviceIndex
```

Gamepad device index.

Definition at line [9337](final__platform__layer_8h_source#l09337) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a25532a579dede5ec0079eb4e466cae85"></a>
## deviceName

```c
const char* fplGamepadEvent::deviceName
```

Device name of the controller.

Definition at line [9333](final__platform__layer_8h_source#l09333) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aae77efecfab7cb2f5b4370a6210e676e"></a>
## state

```c
fplGamepadState fplGamepadEvent::state
```

Full gamepad state.

Definition at line [9331](final__platform__layer_8h_source#l09331) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a900a7963948922f50a1da14ff514bb59"></a>
## type

```c
fplGamepadEventType fplGamepadEvent::type
```

Gamepad event type.

Definition at line [9335](final__platform__layer_8h_source#l09335) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
