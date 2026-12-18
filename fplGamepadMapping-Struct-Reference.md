A complete mapping of raw device inputs onto FPL's logical gamepad layout. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplGamepadInputBinding](fplGamepadInputBinding-Struct-Reference) | [axes](#aa2b1510ac6a491ed89cc9a68e8f951d1) \[[fplGamepadAxisType_Count](Input-types-and-functions#gga7c042cb9a30bb62302c3944ea2dbae45a0a9dd5862e05e977223cdc8a5024404a)\]<br>Bindings for the analog axis slots, indexed by [fplGamepadAxisType](Input-types-and-functions#ga7c042cb9a30bb62302c3944ea2dbae45). |
| [fplGamepadInputBinding](fplGamepadInputBinding-Struct-Reference) | [buttons](#a087605485df99f998908fea859498a83) \[[FPL_GAMEPAD_BUTTON_COUNT](Input-types-and-functions#gaffb41bf6fde10469a1e96f8a92b48b74)\]<br>Bindings for the digital button slots, indexed by [fplGamepadButtonType](Input-types-and-functions#ga9c22becb588a1afe57d40a81b84fba05). |
| [fplGamepadGuid](Input-types-and-functions#ga38835b8a9bc7915e37b5f7460fe738d5) | [guid](#a88ea8a5b8b6a82611f3f89bbae54c6b6)<br>Raw 16-byte device GUID, indexed identically across backends to allow lookup. |
| [fplGamepadPlatform](Input-types-and-functions#gab78149cd0b0b0f83ad09e957b1d71bab) | [platform](#acbed20f2c7906fc8e3be5572e9362bd1)<br>Platform the mapping was authored for. |

<a name="details"></a>
## Detailed Description

A complete mapping of raw device inputs onto FPL's logical gamepad layout.

Definition at line [10598](final-platform-layer-h#l10598) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="aa2b1510ac6a491ed89cc9a68e8f951d1"></a>
## axes

```c
fplGamepadInputBinding fplGamepadMapping::axes[fplGamepadAxisType_Count]
```

Bindings for the analog axis slots, indexed by [fplGamepadAxisType](Input-types-and-functions#ga7c042cb9a30bb62302c3944ea2dbae45).

Definition at line [10604](final-platform-layer-h#l10604) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a087605485df99f998908fea859498a83"></a>
## buttons

```c
fplGamepadInputBinding fplGamepadMapping::buttons[FPL_GAMEPAD_BUTTON_COUNT]
```

Bindings for the digital button slots, indexed by [fplGamepadButtonType](Input-types-and-functions#ga9c22becb588a1afe57d40a81b84fba05).

Definition at line [10602](final-platform-layer-h#l10602) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a88ea8a5b8b6a82611f3f89bbae54c6b6"></a>
## guid

```c
fplGamepadGuid fplGamepadMapping::guid
```

Raw 16-byte device GUID, indexed identically across backends to allow lookup.

Definition at line [10600](final-platform-layer-h#l10600) of file [final_platform_layer.h](final-platform-layer-h).

<a name="acbed20f2c7906fc8e3be5572e9362bd1"></a>
## platform

```c
fplGamepadPlatform fplGamepadMapping::platform
```

Platform the mapping was authored for.

Definition at line [10606](final-platform-layer-h#l10606) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
