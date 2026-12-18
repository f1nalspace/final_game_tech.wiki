A structure containing one set of display mode settings, such as size, refresh rate, etc. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint32_t | [colorBits](#a444dc65a45d2676239ba2aa729aff061)<br>Color depth in bits per pixel. |
| uint32_t | [height](#a4bfe164890bd5e143ff7f8a1f4771c31)<br>The height in screen coordinates. |
| uint32_t | [refreshRate](#ad18bfd87a2bc9f90473759b717772013)<br>The refresh rate in whole Hz as the platform reports it: X11 rounds (59.94 Hz is 60), Win32 mostly cuts off (59). Zero when unknown. |
| uint32_t | [refreshRateMillihertz](#a70ca911679432b0e43a002344a984b24)<br>The exact refresh rate in millihertz (143.995 Hz is 143995). Zero when unknown. A platform that only knows whole Hz reports refreshRate \* 1000. |
| uint32_t | [width](#a4dae25cd54444b7cc9a7e6192fad39ae)<br>The width in screen coordinates. |

<a name="details"></a>
## Detailed Description

A structure containing one set of display mode settings, such as size, refresh rate, etc.

Definition at line [11345](final-platform-layer-h#l11345) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a444dc65a45d2676239ba2aa729aff061"></a>
## colorBits

```c
uint32_t fplDisplayMode::colorBits
```

Color depth in bits per pixel.

Definition at line [11351](final-platform-layer-h#l11351) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a4bfe164890bd5e143ff7f8a1f4771c31"></a>
## height

```c
uint32_t fplDisplayMode::height
```

The height in screen coordinates.

Definition at line [11349](final-platform-layer-h#l11349) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ad18bfd87a2bc9f90473759b717772013"></a>
## refreshRate

```c
uint32_t fplDisplayMode::refreshRate
```

The refresh rate in whole Hz as the platform reports it: X11 rounds (59.94 Hz is 60), Win32 mostly cuts off (59). Zero when unknown.

Definition at line [11353](final-platform-layer-h#l11353) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a70ca911679432b0e43a002344a984b24"></a>
## refreshRateMillihertz

```c
uint32_t fplDisplayMode::refreshRateMillihertz
```

The exact refresh rate in millihertz (143.995 Hz is 143995). Zero when unknown. A platform that only knows whole Hz reports refreshRate \* 1000.

Definition at line [11355](final-platform-layer-h#l11355) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a4dae25cd54444b7cc9a7e6192fad39ae"></a>
## width

```c
uint32_t fplDisplayMode::width
```

The width in screen coordinates.

Definition at line [11347](final-platform-layer-h#l11347) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
