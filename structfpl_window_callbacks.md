# fplWindowCallbacks Struct Reference

Stores the window callbacks. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fpl_window_event_callback](group___settings#ga6dd4b37ffd052f5dd932294b74f7271f) \* | [eventCallback](#a53981b7f9490b78c2ee76a597c4e3f70)<br>Event callback. |
| void \* | [eventUserData](#a15b7795ad5aa94e9c0e8a637f940bf4e)<br>User data pointer for the event callback. |
| [fpl_window_exposed_callback](group___settings#ga73956e87bf84101af6641038448ab53a) \* | [exposedCallback](#af6f8fc3d93e9b0618db99d78c7db2e5b)<br>Expose callback. |
| void \* | [exposedUserData](#a8cc7bb3de48dbf0550a7c52a4b84b435)<br>User data pointer for the expose callback. |

<a name="details"></a>
## Detailed Description

Stores the window callbacks.

Definition at line [6540](final__platform__layer_8h_source#l06540) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a53981b7f9490b78c2ee76a597c4e3f70"></a>
## eventCallback

```c
fpl_window_event_callback* fplWindowCallbacks::eventCallback
```

Event callback.

Definition at line [6546](final__platform__layer_8h_source#l06546) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a15b7795ad5aa94e9c0e8a637f940bf4e"></a>
## eventUserData

```c
void* fplWindowCallbacks::eventUserData
```

User data pointer for the event callback.

Definition at line [6548](final__platform__layer_8h_source#l06548) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="af6f8fc3d93e9b0618db99d78c7db2e5b"></a>
## exposedCallback

```c
fpl_window_exposed_callback* fplWindowCallbacks::exposedCallback
```

Expose callback.

Definition at line [6542](final__platform__layer_8h_source#l06542) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a8cc7bb3de48dbf0550a7c52a4b84b435"></a>
## exposedUserData

```c
void* fplWindowCallbacks::exposedUserData
```

User data pointer for the expose callback.

Definition at line [6544](final__platform__layer_8h_source#l06544) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
