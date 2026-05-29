# fplWindowDropFiles Struct Reference

A structure containing number and dropped files information. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| size_t | [fileCount](#a80bb756cefd279414cb755284746d1c4)<br>Number of dropped files. |
| const char \*\* | [files](#abd14fa0c02e7c29af48a93ee921c1739)<br>File paths (Do not release this memory, it's automatically released after the event is processed). |
| [fplMemoryBlock](structfpl_memory_block) | [internalMemory](#a4d6d7412910e866b6457bff97717fc14)<br>The internal memory block, do not touch. |

<a name="details"></a>
## Detailed Description

A structure containing number and dropped files information.

Definition at line [9728](final__platform__layer_8h_source#l09728) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a80bb756cefd279414cb755284746d1c4"></a>
## fileCount

```c
size_t fplWindowDropFiles::fileCount
```

Number of dropped files.

Definition at line [9734](final__platform__layer_8h_source#l09734) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="abd14fa0c02e7c29af48a93ee921c1739"></a>
## files

```c
const char** fplWindowDropFiles::files
```

File paths (Do not release this memory, it's automatically released after the event is processed).

Definition at line [9732](final__platform__layer_8h_source#l09732) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a4d6d7412910e866b6457bff97717fc14"></a>
## internalMemory

```c
fplMemoryBlock fplWindowDropFiles::internalMemory
```

The internal memory block, do not touch.

Definition at line [9730](final__platform__layer_8h_source#l09730) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
