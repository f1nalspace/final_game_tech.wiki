A struct containing the full mouse state. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplButtonState](Input-types-and-functions#ga6f21f0adeede3ae52f5191ce765afc0a) | [buttonStates](#a4ce08c1b6baf6b0eb3e6d2f096f8a172) \[[fplMouseButtonType_MaxCount](Input-types-and-functions#ggaa049d283866709b2444033d301d52adba7aadd65c36b6626ff7b3fa801d93b058)\]<br>Mouse button states mapped to [fplMouseButtonType](Input-types-and-functions#gaa049d283866709b2444033d301d52adb). |
| float | [wheelDeltaX](#adc2ff3032ad6736bffa5cd02d1da43c2)<br>Accumulated horizontal wheel delta since last poll. |
| float | [wheelDeltaY](#a6466860d21fcad9c3763fd7801c4c6eb)<br>Accumulated vertical wheel delta since last poll. |
| int32_t | [x](#a7c2b44a0f01d9a6d4b89463384683982)<br>X-Position in pixels. |
| int32_t | [y](#a2bc50ac76c9479e4809133aa44a9775c)<br>Y-Position in pixels. |

<a name="details"></a>
## Detailed Description

A struct containing the full mouse state.

Definition at line [10282](final-platform-layer-h#l10282) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a4ce08c1b6baf6b0eb3e6d2f096f8a172"></a>
## buttonStates

```c
fplButtonState fplMouseState::buttonStates[fplMouseButtonType_MaxCount]
```

Mouse button states mapped to [fplMouseButtonType](Input-types-and-functions#gaa049d283866709b2444033d301d52adb).

Definition at line [10284](final-platform-layer-h#l10284) of file [final_platform_layer.h](final-platform-layer-h).

<a name="adc2ff3032ad6736bffa5cd02d1da43c2"></a>
## wheelDeltaX

```c
float fplMouseState::wheelDeltaX
```

Accumulated horizontal wheel delta since last poll.

Definition at line [10292](final-platform-layer-h#l10292) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a6466860d21fcad9c3763fd7801c4c6eb"></a>
## wheelDeltaY

```c
float fplMouseState::wheelDeltaY
```

Accumulated vertical wheel delta since last poll.

Definition at line [10290](final-platform-layer-h#l10290) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a7c2b44a0f01d9a6d4b89463384683982"></a>
## x

```c
int32_t fplMouseState::x
```

X-Position in pixels.

Definition at line [10286](final-platform-layer-h#l10286) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a2bc50ac76c9479e4809133aa44a9775c"></a>
## y

```c
int32_t fplMouseState::y
```

Y-Position in pixels.

Definition at line [10288](final-platform-layer-h#l10288) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
