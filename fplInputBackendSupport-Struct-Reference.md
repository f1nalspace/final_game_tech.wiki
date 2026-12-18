Describes the capabilities of a single input backend. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| const char \* | [name](#ac00953ec25bf3fefebe19311ca6a482e)<br>Human-readable backend name. |
| uint8_t | [padding](#ad28d37dfee6affb21a8f8deabbc331a6) \[4\]<br>Padding to align to 32-bytes. |
| [fplInputSourceType](Settings-Configurations#ga21669fd84cb010b7a08385106ca6d2d0) | [supportedSources](#aa18f2c62d9a5b958e9fa98b6063d6eb7)<br>Bitmask of input sources this backend can serve. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [supportsEvents](#a3ddf779a0eb7fc6bfee222969285be16)<br>True when the backend can deliver events. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [supportsHotplug](#ab7327290935008e9997560efdf41f276)<br>True when the backend supports hotplug notifications. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [supportsPolling](#a188a7b6715a2391757ecdee29ff8009e)<br>True when the backend can be polled for state. |
| [fplInputBackendType](Settings-Configurations#gac79f2e90e55071ee79ac90fe8e4cf849) | [type](#a8654586895e6b760e86b3d20d18ca888)<br>Backend type identifier. |

<a name="details"></a>
## Detailed Description

Describes the capabilities of a single input backend.

Definition at line [10758](final-platform-layer-h#l10758) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ac00953ec25bf3fefebe19311ca6a482e"></a>
## name

```c
const char* fplInputBackendSupport::name
```

Human-readable backend name.

Definition at line [10760](final-platform-layer-h#l10760) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ad28d37dfee6affb21a8f8deabbc331a6"></a>
## padding

```c
uint8_t fplInputBackendSupport::padding[4]
```

Padding to align to 32-bytes.

Definition at line [10772](final-platform-layer-h#l10772) of file [final_platform_layer.h](final-platform-layer-h).

<a name="aa18f2c62d9a5b958e9fa98b6063d6eb7"></a>
## supportedSources

```c
fplInputSourceType fplInputBackendSupport::supportedSources
```

Bitmask of input sources this backend can serve.

Definition at line [10764](final-platform-layer-h#l10764) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a3ddf779a0eb7fc6bfee222969285be16"></a>
## supportsEvents

```c
fpl_b32 fplInputBackendSupport::supportsEvents
```

True when the backend can deliver events.

Definition at line [10766](final-platform-layer-h#l10766) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ab7327290935008e9997560efdf41f276"></a>
## supportsHotplug

```c
fpl_b32 fplInputBackendSupport::supportsHotplug
```

True when the backend supports hotplug notifications.

Definition at line [10770](final-platform-layer-h#l10770) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a188a7b6715a2391757ecdee29ff8009e"></a>
## supportsPolling

```c
fpl_b32 fplInputBackendSupport::supportsPolling
```

True when the backend can be polled for state.

Definition at line [10768](final-platform-layer-h#l10768) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a8654586895e6b760e86b3d20d18ca888"></a>
## type

```c
fplInputBackendType fplInputBackendSupport::type
```

Backend type identifier.

Definition at line [10762](final-platform-layer-h#l10762) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
