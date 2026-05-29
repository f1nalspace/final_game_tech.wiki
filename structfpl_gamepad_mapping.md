# fplGamepadMapping Struct Reference

A complete mapping of raw device inputs onto FPL's logical gamepad layout. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplGamepadInputBinding](structfpl_gamepad_input_binding) | [axes](#aa2b1510ac6a491ed89cc9a68e8f951d1) \[[fplGamepadAxisType_Count](group___input#gga7c042cb9a30bb62302c3944ea2dbae45a0a9dd5862e05e977223cdc8a5024404a)\]<br>Bindings for the analog axis slots, indexed by [fplGamepadAxisType](group___input#ga7c042cb9a30bb62302c3944ea2dbae45). |
| [fplGamepadInputBinding](structfpl_gamepad_input_binding) | [buttons](#a087605485df99f998908fea859498a83) \[[FPL_GAMEPAD_BUTTON_COUNT](group___input#gaffb41bf6fde10469a1e96f8a92b48b74)\]<br>Bindings for the digital button slots, indexed by [fplGamepadButtonType](group___input#ga9c22becb588a1afe57d40a81b84fba05). |
| [fplGamepadGuid](group___input#ga38835b8a9bc7915e37b5f7460fe738d5) | [guid](#a88ea8a5b8b6a82611f3f89bbae54c6b6)<br>Raw 16-byte device GUID, indexed identically across backends to allow lookup. |
| [fplGamepadPlatform](group___input#gab78149cd0b0b0f83ad09e957b1d71bab) | [platform](#acbed20f2c7906fc8e3be5572e9362bd1)<br>Platform the mapping was authored for. |

<a name="details"></a>
## Detailed Description

A complete mapping of raw device inputs onto FPL's logical gamepad layout.

Definition at line [9454](final__platform__layer_8h_source#l09454) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="aa2b1510ac6a491ed89cc9a68e8f951d1"></a>
## axes

```c
fplGamepadInputBinding fplGamepadMapping::axes[fplGamepadAxisType_Count]
```

Bindings for the analog axis slots, indexed by [fplGamepadAxisType](group___input#ga7c042cb9a30bb62302c3944ea2dbae45).

Definition at line [9460](final__platform__layer_8h_source#l09460) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a087605485df99f998908fea859498a83"></a>
## buttons

```c
fplGamepadInputBinding fplGamepadMapping::buttons[FPL_GAMEPAD_BUTTON_COUNT]
```

Bindings for the digital button slots, indexed by [fplGamepadButtonType](group___input#ga9c22becb588a1afe57d40a81b84fba05).

Definition at line [9458](final__platform__layer_8h_source#l09458) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a88ea8a5b8b6a82611f3f89bbae54c6b6"></a>
## guid

```c
fplGamepadGuid fplGamepadMapping::guid
```

Raw 16-byte device GUID, indexed identically across backends to allow lookup.

Definition at line [9456](final__platform__layer_8h_source#l09456) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="acbed20f2c7906fc8e3be5572e9362bd1"></a>
## platform

```c
fplGamepadPlatform fplGamepadMapping::platform
```

Platform the mapping was authored for.

Definition at line [9462](final__platform__layer_8h_source#l09462) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
