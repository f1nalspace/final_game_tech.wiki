# fplGamepadState Struct Reference

A structure containing the entire gamepad state, that defines a full gamepad state in XInput/XBox layout. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| <a name="a9161f328a3a5b61d19cfdd33a6d81003"></a> union { |  |
| <a name="af6cc8bc7899df348ccbb7172a2396d7b"></a> struct { |  |
| <a name="ab82d9af624e05bdbbc4ac183ab5600ed"></a> union { |  |
| <a name="a7af69ccc57936ae03b84554638280f96"></a> struct { |  |
| [fplGamepadButton](structfpl_gamepad_button) [actionDown](#afb21ade0e4a90f3c0a15504db669bc7c) | <br>Action button down. [More...](#afb21ade0e4a90f3c0a15504db669bc7c) |
| [fplGamepadButton](structfpl_gamepad_button) [actionLeft](#aed52f6e55b918160935a6a4aabdf6f25) | <br>Action button left. [More...](#aed52f6e55b918160935a6a4aabdf6f25) |
| [fplGamepadButton](structfpl_gamepad_button) [actionRight](#a9bbd19ac05b38584d6d9e1d7787d314d) | <br>Action button right. [More...](#a9bbd19ac05b38584d6d9e1d7787d314d) |
| [fplGamepadButton](structfpl_gamepad_button) [actionUp](#a517231c5e2e4b5d077ce490adc9aaa53) | <br>Action button up. [More...](#a517231c5e2e4b5d077ce490adc9aaa53) |
| } |  |
| <a name="a75e91d78ea7b05035d5fad7528ace800"></a> struct { |  |
| [fplGamepadButton](structfpl_gamepad_button) [actionA](#aaa0c18a5dded7ae64e8f24192a968f46) | <br>Action button A. [More...](#aaa0c18a5dded7ae64e8f24192a968f46) |
| [fplGamepadButton](structfpl_gamepad_button) [actionB](#aeec8d4cfcad5e2e08b1da2de3ecbc423) | <br>Action button B. [More...](#aeec8d4cfcad5e2e08b1da2de3ecbc423) |
| [fplGamepadButton](structfpl_gamepad_button) [actionX](#aa47171d00b3714600011858352398658) | <br>Action button X. [More...](#aa47171d00b3714600011858352398658) |
| [fplGamepadButton](structfpl_gamepad_button) [actionY](#afca5b4530cfea5971bc4818405ac419e) | <br>Action button Y. [More...](#afca5b4530cfea5971bc4818405ac419e) |
| } |  |
| [fplGamepadButton](structfpl_gamepad_button) [actions](#a475f51d86a1cc1884f38ac756d286fd5) \[4\] | <br>Four action buttons. [More...](#a475f51d86a1cc1884f38ac756d286fd5) |
| } |  |
| [fplGamepadButton](structfpl_gamepad_button) [back](#a663bf124007d0e4b686bbba781d7014f) | <br>Back button. [More...](#a663bf124007d0e4b686bbba781d7014f) |
| [fplGamepadButton](structfpl_gamepad_button) [dpadDown](#ada34b53862e00deed4fde5e2975708e6) | <br>Digital button down. [More...](#ada34b53862e00deed4fde5e2975708e6) |
| [fplGamepadButton](structfpl_gamepad_button) [dpadLeft](#add9e872d2e31d1560bb6eb0bc5a711ba) | <br>Digital button left. [More...](#add9e872d2e31d1560bb6eb0bc5a711ba) |
| [fplGamepadButton](structfpl_gamepad_button) [dpadRight](#a872b1b4c22d24d52c8ff11b2f5337858) | <br>Digital button right. [More...](#a872b1b4c22d24d52c8ff11b2f5337858) |
| [fplGamepadButton](structfpl_gamepad_button) [dpadUp](#a7d5bfe762da3d3c8b0b5491bae72f255) | <br>Digital button up. [More...](#a7d5bfe762da3d3c8b0b5491bae72f255) |
| [fplGamepadButton](structfpl_gamepad_button) [leftShoulder](#a0a82872631b67a25661d17390f2320f9) | <br>Left shoulder button. [More...](#a0a82872631b67a25661d17390f2320f9) |
| [fplGamepadButton](structfpl_gamepad_button) [leftThumb](#afdaa2dfdc8b02e338135f3608b4fbc7e) | <br>Analog left thumb button. [More...](#afdaa2dfdc8b02e338135f3608b4fbc7e) |
| [fplGamepadButton](structfpl_gamepad_button) [rightShoulder](#adc8a9c27dbf1b925bd6edfc0fd11bafa) | <br>Right shoulder button. [More...](#adc8a9c27dbf1b925bd6edfc0fd11bafa) |
| [fplGamepadButton](structfpl_gamepad_button) [rightThumb](#a083925e619fc890bbabfd32ead8b5095) | <br>Analog right thumb button. [More...](#a083925e619fc890bbabfd32ead8b5095) |
| [fplGamepadButton](structfpl_gamepad_button) [start](#aa0e30737eda6234b38b208264535875e) | <br>Start button. [More...](#aa0e30737eda6234b38b208264535875e) |
| } |  |
| [fplGamepadButton](structfpl_gamepad_button) [buttons](#a1794dbb39c890dbc9714b76a9c01ef3b) \[14\] | <br>All gamepad buttons. [More...](#a1794dbb39c890dbc9714b76a9c01ef3b) |
| }; |  |
| const char \* | [deviceName](#ad76a2ddc038612281ca26800f51307f7)<br>Device name. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isActive](#a2ec338f774650194be61fbbf5a1ecff4)<br>Is this device active, which means are any buttons pressed or positions stick changed. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isConnected](#a3e908d1921955f29be07da1e293dc5ca)<br>Is device physically connected. |
| float | [leftStickX](#a4719f95e46642e6d9c738629c7bcbc66)<br>Analog left thumb X in range (-1.0 to 1.0f). |
| float | [leftStickY](#a6ad53989b1085745e54c8322ae3e1a0e)<br>Analog left thumb Y in range (-1.0 to 1.0f). |
| float | [leftTrigger](#a142d15a3aec5ced5da28705d8727c1fe)<br>Analog left trigger in range (0.0 to 1.0f). |
| float | [rightStickX](#a90c0ba955b08e8b1cd275925c24381cf)<br>Analog right thumb X in range (-1.0 to 1.0f). |
| float | [rightStickY](#a665e57d64c366c4d0622ee75bed57262)<br>Analog right thumb Y in range (-1.0 to 1.0f). |
| float | [rightTrigger](#a7af6a2f066f3ae964c56cce59fa99ec9)<br>Analog right trigger in range (0.0 to 1.0f). |

<a name="details"></a>
## Detailed Description

A structure containing the entire gamepad state, that defines a full gamepad state in XInput/XBox layout.

Definition at line [9231](final__platform__layer_8h_source#l09231) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="aaa0c18a5dded7ae64e8f24192a968f46"></a>
## actionA

```c
fplGamepadButton fplGamepadState::actionA
```

Action button A.

Definition at line [9246](final__platform__layer_8h_source#l09246) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aeec8d4cfcad5e2e08b1da2de3ecbc423"></a>
## actionB

```c
fplGamepadButton fplGamepadState::actionB
```

Action button B.

Definition at line [9248](final__platform__layer_8h_source#l09248) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="afb21ade0e4a90f3c0a15504db669bc7c"></a>
## actionDown

```c
fplGamepadButton fplGamepadState::actionDown
```

Action button down.

Definition at line [9256](final__platform__layer_8h_source#l09256) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aed52f6e55b918160935a6a4aabdf6f25"></a>
## actionLeft

```c
fplGamepadButton fplGamepadState::actionLeft
```

Action button left.

Definition at line [9260](final__platform__layer_8h_source#l09260) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a9bbd19ac05b38584d6d9e1d7787d314d"></a>
## actionRight

```c
fplGamepadButton fplGamepadState::actionRight
```

Action button right.

Definition at line [9258](final__platform__layer_8h_source#l09258) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a475f51d86a1cc1884f38ac756d286fd5"></a>
## actions

```c
fplGamepadButton fplGamepadState::actions[4]
```

Four action buttons.

Definition at line [9265](final__platform__layer_8h_source#l09265) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a517231c5e2e4b5d077ce490adc9aaa53"></a>
## actionUp

```c
fplGamepadButton fplGamepadState::actionUp
```

Action button up.

Definition at line [9262](final__platform__layer_8h_source#l09262) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aa47171d00b3714600011858352398658"></a>
## actionX

```c
fplGamepadButton fplGamepadState::actionX
```

Action button X.

Definition at line [9250](final__platform__layer_8h_source#l09250) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="afca5b4530cfea5971bc4818405ac419e"></a>
## actionY

```c
fplGamepadButton fplGamepadState::actionY
```

Action button Y.

Definition at line [9252](final__platform__layer_8h_source#l09252) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a663bf124007d0e4b686bbba781d7014f"></a>
## back

```c
fplGamepadButton fplGamepadState::back
```

Back button.

Definition at line [9271](final__platform__layer_8h_source#l09271) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a1794dbb39c890dbc9714b76a9c01ef3b"></a>
## buttons

```c
fplGamepadButton fplGamepadState::buttons[14]
```

All gamepad buttons.

Definition at line [9284](final__platform__layer_8h_source#l09284) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ad76a2ddc038612281ca26800f51307f7"></a>
## deviceName

```c
const char* fplGamepadState::deviceName
```

Device name.

Definition at line [9288](final__platform__layer_8h_source#l09288) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ada34b53862e00deed4fde5e2975708e6"></a>
## dpadDown

```c
fplGamepadButton fplGamepadState::dpadDown
```

Digital button down.

Definition at line [9239](final__platform__layer_8h_source#l09239) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="add9e872d2e31d1560bb6eb0bc5a711ba"></a>
## dpadLeft

```c
fplGamepadButton fplGamepadState::dpadLeft
```

Digital button left.

Definition at line [9241](final__platform__layer_8h_source#l09241) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a872b1b4c22d24d52c8ff11b2f5337858"></a>
## dpadRight

```c
fplGamepadButton fplGamepadState::dpadRight
```

Digital button right.

Definition at line [9237](final__platform__layer_8h_source#l09237) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a7d5bfe762da3d3c8b0b5491bae72f255"></a>
## dpadUp

```c
fplGamepadButton fplGamepadState::dpadUp
```

Digital button up.

Definition at line [9235](final__platform__layer_8h_source#l09235) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a2ec338f774650194be61fbbf5a1ecff4"></a>
## isActive

```c
fpl_b32 fplGamepadState::isActive
```

Is this device active, which means are any buttons pressed or positions stick changed.

Definition at line [9307](final__platform__layer_8h_source#l09307) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a3e908d1921955f29be07da1e293dc5ca"></a>
## isConnected

```c
fpl_b32 fplGamepadState::isConnected
```

Is device physically connected.

Definition at line [9305](final__platform__layer_8h_source#l09305) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a0a82872631b67a25661d17390f2320f9"></a>
## leftShoulder

```c
fplGamepadButton fplGamepadState::leftShoulder
```

Left shoulder button.

Definition at line [9279](final__platform__layer_8h_source#l09279) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a4719f95e46642e6d9c738629c7bcbc66"></a>
## leftStickX

```c
float fplGamepadState::leftStickX
```

Analog left thumb X in range (-1.0 to 1.0f).

Definition at line [9291](final__platform__layer_8h_source#l09291) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a6ad53989b1085745e54c8322ae3e1a0e"></a>
## leftStickY

```c
float fplGamepadState::leftStickY
```

Analog left thumb Y in range (-1.0 to 1.0f).

Definition at line [9293](final__platform__layer_8h_source#l09293) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="afdaa2dfdc8b02e338135f3608b4fbc7e"></a>
## leftThumb

```c
fplGamepadButton fplGamepadState::leftThumb
```

Analog left thumb button.

Definition at line [9274](final__platform__layer_8h_source#l09274) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a142d15a3aec5ced5da28705d8727c1fe"></a>
## leftTrigger

```c
float fplGamepadState::leftTrigger
```

Analog left trigger in range (0.0 to 1.0f).

Definition at line [9300](final__platform__layer_8h_source#l09300) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="adc8a9c27dbf1b925bd6edfc0fd11bafa"></a>
## rightShoulder

```c
fplGamepadButton fplGamepadState::rightShoulder
```

Right shoulder button.

Definition at line [9281](final__platform__layer_8h_source#l09281) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a90c0ba955b08e8b1cd275925c24381cf"></a>
## rightStickX

```c
float fplGamepadState::rightStickX
```

Analog right thumb X in range (-1.0 to 1.0f).

Definition at line [9295](final__platform__layer_8h_source#l09295) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a665e57d64c366c4d0622ee75bed57262"></a>
## rightStickY

```c
float fplGamepadState::rightStickY
```

Analog right thumb Y in range (-1.0 to 1.0f).

Definition at line [9297](final__platform__layer_8h_source#l09297) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a083925e619fc890bbabfd32ead8b5095"></a>
## rightThumb

```c
fplGamepadButton fplGamepadState::rightThumb
```

Analog right thumb button.

Definition at line [9276](final__platform__layer_8h_source#l09276) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a7af6a2f066f3ae964c56cce59fa99ec9"></a>
## rightTrigger

```c
float fplGamepadState::rightTrigger
```

Analog right trigger in range (0.0 to 1.0f).

Definition at line [9302](final__platform__layer_8h_source#l09302) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aa0e30737eda6234b38b208264535875e"></a>
## start

```c
fplGamepadButton fplGamepadState::start
```

Start button.

Definition at line [9269](final__platform__layer_8h_source#l09269) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
