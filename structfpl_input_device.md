# fplInputDevice Struct Reference

Describes a single input device exposed by some backend. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplInputBackendType](group___settings#gac79f2e90e55071ee79ac90fe8e4cf849) | [backend](#a60732c49d09301f4f78a5d03fde23f33)<br>Backend that owns the device. |
| [fplInputConnectionState](group___input#ga83004aa202e01b7466034fbe15b9fe81) | [connection](#a578e5849d5df2dbb943c93eb82b4f446)<br>Last known connection state. |
| [fplInputDeviceFeatureFlags](group___input#ga59ef02235b792a9dcff14b3a0369525c) | [featureFlags](#a36af2b88def9bd552da96400e7c2e607)<br>Capability flags of the device. |
| [fplInputDeviceGuid](structfpl_input_device_guid) | [guid](#a3adba616964a1cb8b3d02aa9cc5eae98)<br>Stable globally unique identifier for the device. |
| uint32_t | [index](#ad9a0c6e8fb84111f8001cc031bf9cae8)<br>Backend-local device index. |
| char | [name](#a518baa7b8600db66bde9c7db9408979d) \[[FPL_MAX_INPUT_DEVICE_NAME](group___input#ga077c2d438fb8e27166383f209855f01c)\]<br>Display name of the device. |
| [fplInputSourceType](group___settings#ga21669fd84cb010b7a08385106ca6d2d0) | [sourceType](#a800d3fb14dfab92a6685c2f8668803d4)<br>Source kind of the device (exactly one bit set). |
| <a name="ac69d0f74a2320e1bdd6ee2f908dce0f4"></a> union { |  |
| [fplGamepadState](structfpl_gamepad_state) [gamepad](#ad3560445d48ca1ae8162737ba92f06da) |  |
| [fplKeyboardState](structfpl_keyboard_state) [keyboard](#a051f42030e3ac9d46ddd3c33c14a3b2f) |  |
| [fplMouseState](structfpl_mouse_state) [mouse](#a79a54dcbf00288f01229b34efd87ee00) |  |
| } | **state**<br>Optional cached state, valid based on [sourceType](#a800d3fb14dfab92a6685c2f8668803d4). |

<a name="details"></a>
## Detailed Description

Describes a single input device exposed by some backend.

Definition at line [9585](final__platform__layer_8h_source#l09585) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a60732c49d09301f4f78a5d03fde23f33"></a>
## backend

```c
fplInputBackendType fplInputDevice::backend
```

Backend that owns the device.

Definition at line [9595](final__platform__layer_8h_source#l09595) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a578e5849d5df2dbb943c93eb82b4f446"></a>
## connection

```c
fplInputConnectionState fplInputDevice::connection
```

Last known connection state.

Definition at line [9599](final__platform__layer_8h_source#l09599) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a36af2b88def9bd552da96400e7c2e607"></a>
## featureFlags

```c
fplInputDeviceFeatureFlags fplInputDevice::featureFlags
```

Capability flags of the device.

Definition at line [9597](final__platform__layer_8h_source#l09597) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ad3560445d48ca1ae8162737ba92f06da"></a>
## gamepad

```c
fplGamepadState fplInputDevice::gamepad
```

Definition at line [9604](final__platform__layer_8h_source#l09604) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a3adba616964a1cb8b3d02aa9cc5eae98"></a>
## guid

```c
fplInputDeviceGuid fplInputDevice::guid
```

Stable globally unique identifier for the device.

Definition at line [9587](final__platform__layer_8h_source#l09587) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ad9a0c6e8fb84111f8001cc031bf9cae8"></a>
## index

```c
uint32_t fplInputDevice::index
```

Backend-local device index.

Definition at line [9591](final__platform__layer_8h_source#l09591) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a051f42030e3ac9d46ddd3c33c14a3b2f"></a>
## keyboard

```c
fplKeyboardState fplInputDevice::keyboard
```

Definition at line [9602](final__platform__layer_8h_source#l09602) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a79a54dcbf00288f01229b34efd87ee00"></a>
## mouse

```c
fplMouseState fplInputDevice::mouse
```

Definition at line [9603](final__platform__layer_8h_source#l09603) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a518baa7b8600db66bde9c7db9408979d"></a>
## name

```c
char fplInputDevice::name[FPL_MAX_INPUT_DEVICE_NAME]
```

Display name of the device.

Definition at line [9589](final__platform__layer_8h_source#l09589) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a800d3fb14dfab92a6685c2f8668803d4"></a>
## sourceType

```c
fplInputSourceType fplInputDevice::sourceType
```

Source kind of the device (exactly one bit set).

Definition at line [9593](final__platform__layer_8h_source#l09593) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
