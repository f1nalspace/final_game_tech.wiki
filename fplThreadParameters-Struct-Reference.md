Stores creation parameters for [fplThreadCreateWithParameters()](Threading-and-synchronizations-routines#ga02f4f0c966644f8fc5d503b8ad7e6421). [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplThreadPriority](Threading-and-synchronizations-routines#ga60afb1c87d3ea788b4b7d000155a9ce6) | [priority](#a5da263865dbf34f2528131621d72c7ab)<br>The [fplThreadPriority](Threading-and-synchronizations-routines#ga60afb1c87d3ea788b4b7d000155a9ce6). |
| [fpl_run_thread_callback](Threading-and-synchronizations-routines#gaa54962df65b03ccfcc0b243787136068) \* | [runFunc](#a9171e2ab7d8980251576ffdd4fc8a778)<br>The [fpl_run_thread_callback](Threading-and-synchronizations-routines#gaa54962df65b03ccfcc0b243787136068). |
| size_t | [stackSize](#a489bd0d804862f71c3f19769fa658e98)<br>The stack size in bytes or zero for using the default size. |
| void \* | [userData](#acbe42494a83d40d20b33ff9de1f66618)<br>The user data passed to the run callback. |

<a name="details"></a>
## Detailed Description

Stores creation parameters for [fplThreadCreateWithParameters()](Threading-and-synchronizations-routines#ga02f4f0c966644f8fc5d503b8ad7e6421).

Definition at line [8508](final-platform-layer-h#l08508) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a5da263865dbf34f2528131621d72c7ab"></a>
## priority

```c
fplThreadPriority fplThreadParameters::priority
```

The [fplThreadPriority](Threading-and-synchronizations-routines#ga60afb1c87d3ea788b4b7d000155a9ce6).

Definition at line [8516](final-platform-layer-h#l08516) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a9171e2ab7d8980251576ffdd4fc8a778"></a>
## runFunc

```c
fpl_run_thread_callback* fplThreadParameters::runFunc
```

The [fpl_run_thread_callback](Threading-and-synchronizations-routines#gaa54962df65b03ccfcc0b243787136068).

Definition at line [8512](final-platform-layer-h#l08512) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a489bd0d804862f71c3f19769fa658e98"></a>
## stackSize

```c
size_t fplThreadParameters::stackSize
```

The stack size in bytes or zero for using the default size.

Definition at line [8514](final-platform-layer-h#l08514) of file [final_platform_layer.h](final-platform-layer-h).

<a name="acbe42494a83d40d20b33ff9de1f66618"></a>
## userData

```c
void* fplThreadParameters::userData
```

The user data passed to the run callback.

Definition at line [8510](final-platform-layer-h#l08510) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
