# fplInputSettings Struct Reference

Stores input settings. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [allowMultipleGamepadBackends](#a1b361466efb073889f6feb966e341222)<br>When true, multiple gamepad backends (e.g. XInput + DirectInput) may run simultaneously (Default: true). |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [detachFromWindow](#a02d0e3777d438d2f6d9c6db7fbc79035)<br>When true, the input subsystem operates without a user window. Required when [fplInitFlags_Window](group___settings#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b) is not used (Default: false). |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [disabledEvents](#a99ce4a7d960929a39e9c8649a87ff436)<br>Disable input events entirely (Default: false). |
| [fplInputBackendMask](structfpl_input_backend_mask) | [enabledBackends](#a3f4b9b602e4378dd918b71b1e0edeb6c)<br>Bitmask of [fplInputBackendType](group___settings#gac79f2e90e55071ee79ac90fe8e4cf849) values to enable (Default: all bits set, unsupported backends are ignored at init time). |
| [fplInputSourceType](group___settings#ga21669fd84cb010b7a08385106ca6d2d0) | [enabledSources](#a5fcd83549678918fc080ae17d40addce)<br>Bitmask of [fplInputSourceType](group___settings#ga21669fd84cb010b7a08385106ca6d2d0) values to enable (Default: [fplInputSourceType_All](group___settings#gga21669fd84cb010b7a08385106ca6d2d0a9bde35ac6d49787030bcac0ef584766e)). |
| [fplGamepadSettings](structfpl_gamepad_settings) | [gamepad](#acbc14c7e68945ac4ec6883331c40b204)<br>Gamepad settings. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [pollFromWindowEventLoop](#aeb9f0d47b113b0e758a3e363e0ff7fb9)<br>When true, native window events are forwarded to the input subsystem (Default: true). |

<a name="details"></a>
## Detailed Description

Stores input settings.

Definition at line [6788](final__platform__layer_8h_source#l06788) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a1b361466efb073889f6feb966e341222"></a>
## allowMultipleGamepadBackends

```c
fpl_b32 fplInputSettings::allowMultipleGamepadBackends
```

When true, multiple gamepad backends (e.g. XInput + DirectInput) may run simultaneously (Default: true).

Definition at line [6798](final__platform__layer_8h_source#l06798) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a02d0e3777d438d2f6d9c6db7fbc79035"></a>
## detachFromWindow

```c
fpl_b32 fplInputSettings::detachFromWindow
```

When true, the input subsystem operates without a user window. Required when [fplInitFlags_Window](group___settings#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b) is not used (Default: false).

Definition at line [6802](final__platform__layer_8h_source#l06802) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a99ce4a7d960929a39e9c8649a87ff436"></a>
## disabledEvents

```c
fpl_b32 fplInputSettings::disabledEvents
```

Disable input events entirely (Default: false).

Definition at line [6796](final__platform__layer_8h_source#l06796) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a3f4b9b602e4378dd918b71b1e0edeb6c"></a>
## enabledBackends

```c
fplInputBackendMask fplInputSettings::enabledBackends
```

Bitmask of [fplInputBackendType](group___settings#gac79f2e90e55071ee79ac90fe8e4cf849) values to enable (Default: all bits set, unsupported backends are ignored at init time).

Definition at line [6794](final__platform__layer_8h_source#l06794) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a5fcd83549678918fc080ae17d40addce"></a>
## enabledSources

```c
fplInputSourceType fplInputSettings::enabledSources
```

Bitmask of [fplInputSourceType](group___settings#ga21669fd84cb010b7a08385106ca6d2d0) values to enable (Default: [fplInputSourceType_All](group___settings#gga21669fd84cb010b7a08385106ca6d2d0a9bde35ac6d49787030bcac0ef584766e)).

Definition at line [6792](final__platform__layer_8h_source#l06792) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="acbc14c7e68945ac4ec6883331c40b204"></a>
## gamepad

```c
fplGamepadSettings fplInputSettings::gamepad
```

Gamepad settings.

Definition at line [6790](final__platform__layer_8h_source#l06790) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aeb9f0d47b113b0e758a3e363e0ff7fb9"></a>
## pollFromWindowEventLoop

```c
fpl_b32 fplInputSettings::pollFromWindowEventLoop
```

When true, native window events are forwarded to the input subsystem (Default: true).

Definition at line [6800](final__platform__layer_8h_source#l06800) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
