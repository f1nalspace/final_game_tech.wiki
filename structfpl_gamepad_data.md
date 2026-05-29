# fplGamepadData Struct Reference

Backend-agnostic snapshot of raw device input that a [fplGamepadMapping](structfpl_gamepad_mapping) operates on. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| float | [axes](#a972b231e21dbb58d0af2f17c5f4046c9) \[[FPL_GAMEPAD_DATA_MAX_AXES](group___input#ga631e3f09b52956c6f5b33559de10b4da)\]<br>Raw analog axes in SDL convention (-1 .. +1, triggers idle at -1). |
| uint32_t | [axisCount](#af3fd8eec17202fafa70af62f2412842e)<br>Number of valid entries in [axes](#a972b231e21dbb58d0af2f17c5f4046c9). |
| uint32_t | [buttonCount](#a8e1c356c1f38eb7789b27f95ea9a3929)<br>Number of valid entries in [buttons](#a08f675a22b7884b20867c4be085eb3c2). |
| bool | [buttons](#a08f675a22b7884b20867c4be085eb3c2) \[[FPL_GAMEPAD_DATA_MAX_BUTTONS](group___input#ga22ba0f13879a482c097800e3b7172257)\]<br>Raw digital buttons (true when pressed). |
| uint32_t | [hatCount](#acc4b64f476b8371212d3adef99295ab4)<br>Number of valid entries in [hats](#aa92dd16e9be765066c9bd302eb2e9c30). |
| uint8_t | [hats](#aa92dd16e9be765066c9bd302eb2e9c30) \[[FPL_GAMEPAD_DATA_MAX_HATS](group___input#ga038142cd54049c4e856cd2ae51733d2f)\]<br>Raw hat masks (bit 1=up, 2=right, 4=down, 8=left). |

<a name="details"></a>
## Detailed Description

Backend-agnostic snapshot of raw device input that a [fplGamepadMapping](structfpl_gamepad_mapping) operates on.

Definition at line [9476](final__platform__layer_8h_source#l09476) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a972b231e21dbb58d0af2f17c5f4046c9"></a>
## axes

```c
float fplGamepadData::axes[FPL_GAMEPAD_DATA_MAX_AXES]
```

Raw analog axes in SDL convention (-1 .. +1, triggers idle at -1).

Definition at line [9478](final__platform__layer_8h_source#l09478) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="af3fd8eec17202fafa70af62f2412842e"></a>
## axisCount

```c
uint32_t fplGamepadData::axisCount
```

Number of valid entries in [axes](#a972b231e21dbb58d0af2f17c5f4046c9).

Definition at line [9486](final__platform__layer_8h_source#l09486) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a8e1c356c1f38eb7789b27f95ea9a3929"></a>
## buttonCount

```c
uint32_t fplGamepadData::buttonCount
```

Number of valid entries in [buttons](#a08f675a22b7884b20867c4be085eb3c2).

Definition at line [9484](final__platform__layer_8h_source#l09484) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a08f675a22b7884b20867c4be085eb3c2"></a>
## buttons

```c
bool fplGamepadData::buttons[FPL_GAMEPAD_DATA_MAX_BUTTONS]
```

Raw digital buttons (true when pressed).

Definition at line [9480](final__platform__layer_8h_source#l09480) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="acc4b64f476b8371212d3adef99295ab4"></a>
## hatCount

```c
uint32_t fplGamepadData::hatCount
```

Number of valid entries in [hats](#aa92dd16e9be765066c9bd302eb2e9c30).

Definition at line [9488](final__platform__layer_8h_source#l09488) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aa92dd16e9be765066c9bd302eb2e9c30"></a>
## hats

```c
uint8_t fplGamepadData::hats[FPL_GAMEPAD_DATA_MAX_HATS]
```

Raw hat masks (bit 1=up, 2=right, 4=down, 8=left).

Definition at line [9482](final__platform__layer_8h_source#l09482) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
