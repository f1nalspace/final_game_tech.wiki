# fplEvent Struct Reference

A structure containing event data for all event types (Window, Keyboard, Mouse, etc.). [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| <a name="a13e66ae8ebda50adb2d9e70641b51496"></a> union { |  |
| [fplGamepadEvent](structfpl_gamepad_event) [gamepad](#a8bbf3047cecd0a335c0f09386315fc55) | <br>Gamepad event data. [More...](#a8bbf3047cecd0a335c0f09386315fc55) |
| [fplKeyboardEvent](structfpl_keyboard_event) [keyboard](#a29d23ed09af5c0bce1d830da57fbdd35) | <br>Keyboard event data. [More...](#a29d23ed09af5c0bce1d830da57fbdd35) |
| [fplMouseEvent](structfpl_mouse_event) [mouse](#a0df1e54e5c13041401df25bccdd7ca3c) | <br>Mouse event data. [More...](#a0df1e54e5c13041401df25bccdd7ca3c) |
| [fplWindowEvent](structfpl_window_event) [window](#a41dd5959e93deb482abef5ba876bd81c) | <br>Window event data. [More...](#a41dd5959e93deb482abef5ba876bd81c) |
| }; |  |
| [fplEventType](group___window_events#gacec7e6de96579b8bfcd84f8fecc1fb56) | [type](#a8d88ff7cfdc3f94204f388712da202d7)<br>Event type. |

<a name="details"></a>
## Detailed Description

A structure containing event data for all event types (Window, Keyboard, Mouse, etc.).

Definition at line [9839](final__platform__layer_8h_source#l09839) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a8bbf3047cecd0a335c0f09386315fc55"></a>
## gamepad

```c
fplGamepadEvent fplEvent::gamepad
```

Gamepad event data.

Definition at line [9850](final__platform__layer_8h_source#l09850) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a29d23ed09af5c0bce1d830da57fbdd35"></a>
## keyboard

```c
fplKeyboardEvent fplEvent::keyboard
```

Keyboard event data.

Definition at line [9846](final__platform__layer_8h_source#l09846) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a0df1e54e5c13041401df25bccdd7ca3c"></a>
## mouse

```c
fplMouseEvent fplEvent::mouse
```

Mouse event data.

Definition at line [9848](final__platform__layer_8h_source#l09848) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a8d88ff7cfdc3f94204f388712da202d7"></a>
## type

```c
fplEventType fplEvent::type
```

Event type.

Definition at line [9841](final__platform__layer_8h_source#l09841) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a41dd5959e93deb482abef5ba876bd81c"></a>
## window

```c
fplWindowEvent fplEvent::window
```

Window event data.

Definition at line [9844](final__platform__layer_8h_source#l09844) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
