A structure containing the entire gamepad state, that defines a full gamepad state in XInput/XBox layout. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| union | [\[union\].__unnamed0__](fplGamepadState-union-unnamed0-Union-Reference) |

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| <a name="a9161f328a3a5b61d19cfdd33a6d81003"></a> [union](fplGamepadState-union-unnamed0-Union-Reference) |  |
| const char \* | [deviceName](#ad76a2ddc038612281ca26800f51307f7)<br>Device name. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isActive](#a2ec338f774650194be61fbbf5a1ecff4)<br>Is this device active, which means are any buttons pressed or positions stick changed. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isConnected](#a3e908d1921955f29be07da1e293dc5ca)<br>Is device physically connected. |
| float | [leftStickX](#a4719f95e46642e6d9c738629c7bcbc66)<br>Analog left thumb X in range (-1.0 to 1.0f). |
| float | [leftStickY](#a6ad53989b1085745e54c8322ae3e1a0e)<br>Analog left thumb Y in range (-1.0 to 1.0f). |
| float | [leftTrigger](#a142d15a3aec5ced5da28705d8727c1fe)<br>Analog left trigger in range (0.0 to 1.0f). |
| float | [rightStickX](#a90c0ba955b08e8b1cd275925c24381cf)<br>Analog right thumb X in range (-1.0 to 1.0f). |
| float | [rightStickY](#a665e57d64c366c4d0622ee75bed57262)<br>Analog right thumb Y in range (-1.0 to 1.0f). |
| float | [rightTrigger](#a7af6a2f066f3ae964c56cce59fa99ec9)<br>Analog right trigger in range (0.0 to 1.0f). |

<a name="details"></a>
## Detailed Description

A structure containing the entire gamepad state, that defines a full gamepad state in XInput/XBox layout.

Definition at line [10373](final-platform-layer-h#l10373) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ad76a2ddc038612281ca26800f51307f7"></a>
## deviceName

```c
const char* fplGamepadState::deviceName
```

Device name.

Definition at line [10430](final-platform-layer-h#l10430) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a2ec338f774650194be61fbbf5a1ecff4"></a>
## isActive

```c
fpl_b32 fplGamepadState::isActive
```

Is this device active, which means are any buttons pressed or positions stick changed.

Definition at line [10449](final-platform-layer-h#l10449) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a3e908d1921955f29be07da1e293dc5ca"></a>
## isConnected

```c
fpl_b32 fplGamepadState::isConnected
```

Is device physically connected.

Definition at line [10447](final-platform-layer-h#l10447) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a4719f95e46642e6d9c738629c7bcbc66"></a>
## leftStickX

```c
float fplGamepadState::leftStickX
```

Analog left thumb X in range (-1.0 to 1.0f).

Definition at line [10433](final-platform-layer-h#l10433) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a6ad53989b1085745e54c8322ae3e1a0e"></a>
## leftStickY

```c
float fplGamepadState::leftStickY
```

Analog left thumb Y in range (-1.0 to 1.0f).

Definition at line [10435](final-platform-layer-h#l10435) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a142d15a3aec5ced5da28705d8727c1fe"></a>
## leftTrigger

```c
float fplGamepadState::leftTrigger
```

Analog left trigger in range (0.0 to 1.0f).

Definition at line [10442](final-platform-layer-h#l10442) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a90c0ba955b08e8b1cd275925c24381cf"></a>
## rightStickX

```c
float fplGamepadState::rightStickX
```

Analog right thumb X in range (-1.0 to 1.0f).

Definition at line [10437](final-platform-layer-h#l10437) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a665e57d64c366c4d0622ee75bed57262"></a>
## rightStickY

```c
float fplGamepadState::rightStickY
```

Analog right thumb Y in range (-1.0 to 1.0f).

Definition at line [10439](final-platform-layer-h#l10439) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a7af6a2f066f3ae964c56cce59fa99ec9"></a>
## rightTrigger

```c
float fplGamepadState::rightTrigger
```

Analog right trigger in range (0.0 to 1.0f).

Definition at line [10444](final-platform-layer-h#l10444) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
