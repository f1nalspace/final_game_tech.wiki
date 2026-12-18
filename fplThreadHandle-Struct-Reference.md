Stores the thread handle structure. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| volatile [fplThreadState](Threading-and-synchronizations-routines#ga037f3ad678a072746a681e9775340b5e) | [currentState](#a932010ffbc5d65a6f8a7961f23625945)<br>Thread state. |
| volatile uint32_t | [generation](#aa5a318188906bd6b71633a88e8086918)<br>Counts how often this slot was handed to a new thread. A wait remembers it, because the identifier of an ended thread can be reused by the system for the next one. |
| uint64_t | [id](#a56637f6d46d4988c590f96e68d9926ea)<br>The identifier of the thread. |
| [fplInternalThreadHandle](fplInternalThreadHandle-Union-Reference) | [internalHandle](#a41f9559e9bc9299c6f89cadae546486e)<br>The internal thread handle. |
| volatile [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isStopping](#ab6e8999589703bacacaf2dbb3be4d5c9)<br>Is this thread stopping. |
| volatile [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [isValid](#a5878de9548e7f59379ed9c2ac6883f34)<br>Is this thread valid. |
| [fplThreadParameters](fplThreadParameters-Struct-Reference) | [parameters](#a4cc242b6e0b4c7e4c0fce1793bee2f45)<br>The initial [fplThreadParameters](fplThreadParameters-Struct-Reference). |

<a name="details"></a>
## Detailed Description

Stores the thread handle structure.

Definition at line [8523](final-platform-layer-h#l08523) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a932010ffbc5d65a6f8a7961f23625945"></a>
## currentState

```c
volatile fplThreadState fplThreadHandle::currentState
```

Thread state.

Definition at line [8529](final-platform-layer-h#l08529) of file [final_platform_layer.h](final-platform-layer-h).

<a name="aa5a318188906bd6b71633a88e8086918"></a>
## generation

```c
volatile uint32_t fplThreadHandle::generation
```

Counts how often this slot was handed to a new thread. A wait remembers it, because the identifier of an ended thread can be reused by the system for the next one.

Definition at line [8538](final-platform-layer-h#l08538) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a56637f6d46d4988c590f96e68d9926ea"></a>
## id

```c
uint64_t fplThreadHandle::id
```

The identifier of the thread.

Definition at line [8532](final-platform-layer-h#l08532) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a41f9559e9bc9299c6f89cadae546486e"></a>
## internalHandle

```c
fplInternalThreadHandle fplThreadHandle::internalHandle
```

The internal thread handle.

Definition at line [8525](final-platform-layer-h#l08525) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ab6e8999589703bacacaf2dbb3be4d5c9"></a>
## isStopping

```c
volatile fpl_b32 fplThreadHandle::isStopping
```

Is this thread stopping.

Definition at line [8536](final-platform-layer-h#l08536) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a5878de9548e7f59379ed9c2ac6883f34"></a>
## isValid

```c
volatile fpl_b32 fplThreadHandle::isValid
```

Is this thread valid.

Definition at line [8534](final-platform-layer-h#l08534) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a4cc242b6e0b4c7e4c0fce1793bee2f45"></a>
## parameters

```c
fplThreadParameters fplThreadHandle::parameters
```

The initial [fplThreadParameters](fplThreadParameters-Struct-Reference).

Definition at line [8527](final-platform-layer-h#l08527) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
