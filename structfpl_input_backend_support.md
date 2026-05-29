# fplInputBackendSupport Struct Reference

Describes the capabilities of a single input backend. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| const char \* | [name](#ac00953ec25bf3fefebe19311ca6a482e)<br>Human-readable backend name. |
| uint8_t | [padding](#ad28d37dfee6affb21a8f8deabbc331a6) \[4\]<br>Padding to align to 32-bytes. |
| [fplInputSourceType](group___settings#ga21669fd84cb010b7a08385106ca6d2d0) | [supportedSources](#aa18f2c62d9a5b958e9fa98b6063d6eb7)<br>Bitmask of input sources this backend can serve. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [supportsEvents](#a3ddf779a0eb7fc6bfee222969285be16)<br>True when the backend can deliver events. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [supportsHotplug](#ab7327290935008e9997560efdf41f276)<br>True when the backend supports hotplug notifications. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [supportsPolling](#a188a7b6715a2391757ecdee29ff8009e)<br>True when the backend can be polled for state. |
| [fplInputBackendType](group___settings#gac79f2e90e55071ee79ac90fe8e4cf849) | [type](#a8654586895e6b760e86b3d20d18ca888)<br>Backend type identifier. |

<a name="details"></a>
## Detailed Description

Describes the capabilities of a single input backend.

Definition at line [9612](final__platform__layer_8h_source#l09612) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ac00953ec25bf3fefebe19311ca6a482e"></a>
## name

```c
const char* fplInputBackendSupport::name
```

Human-readable backend name.

Definition at line [9614](final__platform__layer_8h_source#l09614) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ad28d37dfee6affb21a8f8deabbc331a6"></a>
## padding

```c
uint8_t fplInputBackendSupport::padding[4]
```

Padding to align to 32-bytes.

Definition at line [9626](final__platform__layer_8h_source#l09626) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="aa18f2c62d9a5b958e9fa98b6063d6eb7"></a>
## supportedSources

```c
fplInputSourceType fplInputBackendSupport::supportedSources
```

Bitmask of input sources this backend can serve.

Definition at line [9618](final__platform__layer_8h_source#l09618) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a3ddf779a0eb7fc6bfee222969285be16"></a>
## supportsEvents

```c
fpl_b32 fplInputBackendSupport::supportsEvents
```

True when the backend can deliver events.

Definition at line [9620](final__platform__layer_8h_source#l09620) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ab7327290935008e9997560efdf41f276"></a>
## supportsHotplug

```c
fpl_b32 fplInputBackendSupport::supportsHotplug
```

True when the backend supports hotplug notifications.

Definition at line [9624](final__platform__layer_8h_source#l09624) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a188a7b6715a2391757ecdee29ff8009e"></a>
## supportsPolling

```c
fpl_b32 fplInputBackendSupport::supportsPolling
```

True when the backend can be polled for state.

Definition at line [9622](final__platform__layer_8h_source#l09622) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a8654586895e6b760e86b3d20d18ca888"></a>
## type

```c
fplInputBackendType fplInputBackendSupport::type
```

Backend type identifier.

Definition at line [9616](final__platform__layer_8h_source#l09616) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
