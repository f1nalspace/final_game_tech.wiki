A structure containing event data for all event types (Window, Keyboard, Mouse, etc.). [More...](#details)

`#include <final_platform_layer.h>`

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| union | [\[union\].__unnamed0__](fplEvent-union-unnamed0-Union-Reference) |

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| <a name="a13e66ae8ebda50adb2d9e70641b51496"></a> [union](fplEvent-union-unnamed0-Union-Reference) |  |
| [fplEventType](Window-events#gacec7e6de96579b8bfcd84f8fecc1fb56) | [type](#a8d88ff7cfdc3f94204f388712da202d7)<br>Event type. |
| [fplWindowHandle](fplWindowHandle-Struct-Reference) \* | [windowHandle](#acd0e2467912bd54a1c2f913a8e2fde18)<br>The window the event belongs to (see [fplWindowGetMain()](Window-functions-for-a-given-window#gae5f27cf23aa579f5525e4536b534d098)), null for events without a window like the gamepad events. Only compare it, it may belong to a window that does not exist anymore. |

<a name="details"></a>
## Detailed Description

A structure containing event data for all event types (Window, Keyboard, Mouse, etc.).

Definition at line [11009](final-platform-layer-h#l11009) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a8d88ff7cfdc3f94204f388712da202d7"></a>
## type

```c
fplEventType fplEvent::type
```

Event type.

Definition at line [11011](final-platform-layer-h#l11011) of file [final_platform_layer.h](final-platform-layer-h).

<a name="acd0e2467912bd54a1c2f913a8e2fde18"></a>
## windowHandle

```c
fplWindowHandle* fplEvent::windowHandle
```

The window the event belongs to (see [fplWindowGetMain()](Window-functions-for-a-given-window#gae5f27cf23aa579f5525e4536b534d098)), null for events without a window like the gamepad events. Only compare it, it may belong to a window that does not exist anymore.

Definition at line [11023](final-platform-layer-h#l11023) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
