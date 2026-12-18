A structure containing mouse event data (Type, Button, Position, etc.). [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplButtonState](Input-types-and-functions#ga6f21f0adeede3ae52f5191ce765afc0a) | [buttonState](#a932ae0e4d2d112487dc8bf955630e05c)<br>Button state. |
| int32_t | [deltaX](#a80faa4b6b562e70a6dc1f5cbeb9bd241)<br>Horizontal movement since the previous move event in pixels, zero for the first move after the cursor entered the window, the focus came back or the cursor was warped. In the relative mouse mode the raw movement of the device. |
| int32_t | [deltaY](#ab5555fcd55d07ec2fe6fa0ead85b607d)<br>Vertical movement since the previous move event in pixels, zero for the first move after the cursor entered the window, the focus came back or the cursor was warped. In the relative mouse mode the raw movement of the device. |
| [fplMouseButtonType](Input-types-and-functions#gaa049d283866709b2444033d301d52adb) | [mouseButton](#a4075c84490f50d5b4dc60244c80f1059)<br>Mouse button. |
| int32_t | [mouseX](#a4113a1a9a06a493f562e9b5e596ef2f2)<br>Mouse X-Position. |
| int32_t | [mouseY](#a9643b20df47c44c02ad1dd10fbafc5ec)<br>Mouse Y-Position. |
| [fplMouseEventType](Window-events#ga825990da2e7f0093ff60bf3ca1bcf457) | [type](#a77b3328a262df1488492bb73e35ed385)<br>Mouse event type. |
| float | [wheelDelta](#ac62504605aa3fe0b4f32f8d5dad0ad2a)<br>Mouse wheel delta. Vertical for [fplMouseEventType_Wheel](Window-events#gga825990da2e7f0093ff60bf3ca1bcf457a8c1bfd673adf0c4ae2666808137737b9), positive when the wheel turned up (away from the user). Horizontal for [fplMouseEventType_HorizontalWheel](Window-events#gga825990da2e7f0093ff60bf3ca1bcf457ac9f559254e34e8b7eddd498c39c754d0), positive to the right. |

<a name="details"></a>
## Detailed Description

A structure containing mouse event data (Type, Button, Position, etc.).

Definition at line [10969](final-platform-layer-h#l10969) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a932ae0e4d2d112487dc8bf955630e05c"></a>
## buttonState

```c
fplButtonState fplMouseEvent::buttonState
```

Button state.

Definition at line [10975](final-platform-layer-h#l10975) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a80faa4b6b562e70a6dc1f5cbeb9bd241"></a>
## deltaX

```c
int32_t fplMouseEvent::deltaX
```

Horizontal movement since the previous move event in pixels, zero for the first move after the cursor entered the window, the focus came back or the cursor was warped. In the relative mouse mode the raw movement of the device.

Definition at line [10983](final-platform-layer-h#l10983) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ab5555fcd55d07ec2fe6fa0ead85b607d"></a>
## deltaY

```c
int32_t fplMouseEvent::deltaY
```

Vertical movement since the previous move event in pixels, zero for the first move after the cursor entered the window, the focus came back or the cursor was warped. In the relative mouse mode the raw movement of the device.

Definition at line [10985](final-platform-layer-h#l10985) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a4075c84490f50d5b4dc60244c80f1059"></a>
## mouseButton

```c
fplMouseButtonType fplMouseEvent::mouseButton
```

Mouse button.

Definition at line [10973](final-platform-layer-h#l10973) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a4113a1a9a06a493f562e9b5e596ef2f2"></a>
## mouseX

```c
int32_t fplMouseEvent::mouseX
```

Mouse X-Position.

Definition at line [10977](final-platform-layer-h#l10977) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a9643b20df47c44c02ad1dd10fbafc5ec"></a>
## mouseY

```c
int32_t fplMouseEvent::mouseY
```

Mouse Y-Position.

Definition at line [10979](final-platform-layer-h#l10979) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a77b3328a262df1488492bb73e35ed385"></a>
## type

```c
fplMouseEventType fplMouseEvent::type
```

Mouse event type.

Definition at line [10971](final-platform-layer-h#l10971) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ac62504605aa3fe0b4f32f8d5dad0ad2a"></a>
## wheelDelta

```c
float fplMouseEvent::wheelDelta
```

Mouse wheel delta. Vertical for [fplMouseEventType_Wheel](Window-events#gga825990da2e7f0093ff60bf3ca1bcf457a8c1bfd673adf0c4ae2666808137737b9), positive when the wheel turned up (away from the user). Horizontal for [fplMouseEventType_HorizontalWheel](Window-events#gga825990da2e7f0093ff60bf3ca1bcf457ac9f559254e34e8b7eddd498c39c754d0), positive to the right.

Definition at line [10981](final-platform-layer-h#l10981) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
