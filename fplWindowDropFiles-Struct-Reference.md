A structure containing number and dropped files information. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| size_t | [fileCount](#a80bb756cefd279414cb755284746d1c4)<br>Number of dropped files. |
| const char \*\* | [files](#abd14fa0c02e7c29af48a93ee921c1739)<br>File paths, valid until the next [fplWindowUpdate()](Window-functions#ga34a1b00f8242ccf7359f7037353aecc6) or [fplPollEvents()](Window-events#gab963a771d8b9c886d6a9ca79fe25b029) - copy them to keep them longer (Do not release this memory, it's released automatically). |
| [fplMemoryBlock](fplMemoryBlock-Struct-Reference) | [internalMemory](#a4d6d7412910e866b6457bff97717fc14)<br>The internal memory block, do not touch. |

<a name="details"></a>
## Detailed Description

A structure containing number and dropped files information.

Definition at line [10886](final-platform-layer-h#l10886) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a80bb756cefd279414cb755284746d1c4"></a>
## fileCount

```c
size_t fplWindowDropFiles::fileCount
```

Number of dropped files.

Definition at line [10892](final-platform-layer-h#l10892) of file [final_platform_layer.h](final-platform-layer-h).

<a name="abd14fa0c02e7c29af48a93ee921c1739"></a>
## files

```c
const char** fplWindowDropFiles::files
```

File paths, valid until the next [fplWindowUpdate()](Window-functions#ga34a1b00f8242ccf7359f7037353aecc6) or [fplPollEvents()](Window-events#gab963a771d8b9c886d6a9ca79fe25b029) - copy them to keep them longer (Do not release this memory, it's released automatically).

Definition at line [10890](final-platform-layer-h#l10890) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a4d6d7412910e866b6457bff97717fc14"></a>
## internalMemory

```c
fplMemoryBlock fplWindowDropFiles::internalMemory
```

The internal memory block, do not touch.

Definition at line [10888](final-platform-layer-h#l10888) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
