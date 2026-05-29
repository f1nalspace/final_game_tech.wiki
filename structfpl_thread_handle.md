# fplThreadHandle Struct Reference

Stores the thread handle structure. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| volatile [fplThreadState](group___threading#ga037f3ad678a072746a681e9775340b5e) | [currentState](#a932010ffbc5d65a6f8a7961f23625945)<br>Thread state. |
| uint64_t | [id](#a56637f6d46d4988c590f96e68d9926ea)<br>The identifier of the thread. |
| [fplInternalThreadHandle](unionfpl_internal_thread_handle) | [internalHandle](#a41f9559e9bc9299c6f89cadae546486e)<br>The internal thread handle. |
| volatile [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isStopping](#ab6e8999589703bacacaf2dbb3be4d5c9)<br>Is this thread stopping. |
| volatile [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [isValid](#a5878de9548e7f59379ed9c2ac6883f34)<br>Is this thread valid. |
| [fplThreadParameters](structfpl_thread_parameters) | [parameters](#a4cc242b6e0b4c7e4c0fce1793bee2f45)<br>The initial [fplThreadParameters](structfpl_thread_parameters). |

<a name="details"></a>
## Detailed Description

Stores the thread handle structure.

Definition at line [7409](final__platform__layer_8h_source#l07409) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a932010ffbc5d65a6f8a7961f23625945"></a>
## currentState

```c
volatile fplThreadState fplThreadHandle::currentState
```

Thread state.

Definition at line [7415](final__platform__layer_8h_source#l07415) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a56637f6d46d4988c590f96e68d9926ea"></a>
## id

```c
uint64_t fplThreadHandle::id
```

The identifier of the thread.

Definition at line [7418](final__platform__layer_8h_source#l07418) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a41f9559e9bc9299c6f89cadae546486e"></a>
## internalHandle

```c
fplInternalThreadHandle fplThreadHandle::internalHandle
```

The internal thread handle.

Definition at line [7411](final__platform__layer_8h_source#l07411) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ab6e8999589703bacacaf2dbb3be4d5c9"></a>
## isStopping

```c
volatile fpl_b32 fplThreadHandle::isStopping
```

Is this thread stopping.

Definition at line [7422](final__platform__layer_8h_source#l07422) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a5878de9548e7f59379ed9c2ac6883f34"></a>
## isValid

```c
volatile fpl_b32 fplThreadHandle::isValid
```

Is this thread valid.

Definition at line [7420](final__platform__layer_8h_source#l07420) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a4cc242b6e0b4c7e4c0fce1793bee2f45"></a>
## parameters

```c
fplThreadParameters fplThreadHandle::parameters
```

The initial [fplThreadParameters](structfpl_thread_parameters).

Definition at line [7413](final__platform__layer_8h_source#l07413) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
