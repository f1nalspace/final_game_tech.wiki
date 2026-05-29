A structure containing the information for a file or directory (name, type, attributes, etc.). [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplFileAttributeFlags](Files-IO-functions#gaa851beac4d192774aa40d8ea6db3a92e) | [attributes](#aebde3c35f66c64697a11eb6e503b56c9)<br>Attributes. |
| [fplInternalFileEntryHandle](fplInternalFileEntryHandle-Union-Reference) | [internalHandle](#ab436ed166e6138f8a3c4b51bd99e03b6)<br>Internal file handle. |
| [fplInternalFileRootInfo](fplInternalFileRootInfo-Struct-Reference) | [internalRoot](#a23d15c7b4dcd3ceb6aee30da7f74df16)<br>Internal root info. |
| char | [name](#ad2c029d1e421f4560cf7940415a1ab84) \[[FPL_MAX_FILENAME_LENGTH](Constants#ga24d23ca724032fbd63394e69145d94ad)\]<br>Name. |
| [fplFilePermissions](fplFilePermissions-Union-Reference) | [permissions](#a64d6c397380b582f344d838c5a50ac15)<br>Permissions. |
| size_t | [size](#a8234a4c00394dad6caeb41e96e4f439d)<br>Size (Zero when not a file). |
| [fplFileTimeStamps](fplFileTimeStamps-Struct-Reference) | [timeStamps](#adfc051c1f6b9d3a373d6fff249174a7e)<br>Time stamps. |
| [fplFileEntryType](Files-IO-functions#gadba9ac7fcf14797bdcd438f4258c986e) | [type](#a3fa7ba812f6968d018f4bd1568987b74)<br>Entry type. |

<a name="details"></a>
## Detailed Description

A structure containing the information for a file or directory (name, type, attributes, etc.).

Definition at line [8253](final-platform-layer-h#l08253) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="aebde3c35f66c64697a11eb6e503b56c9"></a>
## attributes

```c
fplFileAttributeFlags fplFileEntry::attributes
```

Attributes.

Definition at line [8267](final-platform-layer-h#l08267) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ab436ed166e6138f8a3c4b51bd99e03b6"></a>
## internalHandle

```c
fplInternalFileEntryHandle fplFileEntry::internalHandle
```

Internal file handle.

Definition at line [8257](final-platform-layer-h#l08257) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a23d15c7b4dcd3ceb6aee30da7f74df16"></a>
## internalRoot

```c
fplInternalFileRootInfo fplFileEntry::internalRoot
```

Internal root info.

Definition at line [8259](final-platform-layer-h#l08259) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ad2c029d1e421f4560cf7940415a1ab84"></a>
## name

```c
char fplFileEntry::name[FPL_MAX_FILENAME_LENGTH]
```

Name.

Definition at line [8255](final-platform-layer-h#l08255) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a64d6c397380b582f344d838c5a50ac15"></a>
## permissions

```c
fplFilePermissions fplFileEntry::permissions
```

Permissions.

Definition at line [8263](final-platform-layer-h#l08263) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a8234a4c00394dad6caeb41e96e4f439d"></a>
## size

```c
size_t fplFileEntry::size
```

Size (Zero when not a file).

Definition at line [8269](final-platform-layer-h#l08269) of file [final_platform_layer.h](final-platform-layer-h).

<a name="adfc051c1f6b9d3a373d6fff249174a7e"></a>
## timeStamps

```c
fplFileTimeStamps fplFileEntry::timeStamps
```

Time stamps.

Definition at line [8261](final-platform-layer-h#l08261) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a3fa7ba812f6968d018f4bd1568987b74"></a>
## type

```c
fplFileEntryType fplFileEntry::type
```

Entry type.

Definition at line [8265](final-platform-layer-h#l08265) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
