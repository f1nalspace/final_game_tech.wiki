# fplMemoryInfos Struct Reference

Stores information about the current memory usage. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint64_t | [freeCacheSize](#af7fc176989acb14f8a2b65f0b7778680)<br>Available size of the memory cache in bytes. |
| uint64_t | [freePageCount](#a04138407969d5365a302b5b148cb6206)<br>Number of available memory pages. |
| uint64_t | [freePhysicalSize](#a9a7f8746b5fa5fccf4a3992673ad2a50)<br>Available physical memory in bytes. |
| uint64_t | [installedPhysicalSize](#a01e84f33ad5accaa3798a1c709fe00f9)<br>Size of physical installed memory in bytes. |
| uint64_t | [pageSize](#ad1ae6cb23b36c6e51f54b4b7eecfa42b)<br>Page size in bytes. |
| uint64_t | [totalCacheSize](#a3addc024ffec6c478212bba38dcb9a38)<br>Total size of memory cache in bytes. |
| uint64_t | [totalPageCount](#a955c41798d1b56d5d4b4c54627fed249)<br>Total number of memory pages. |
| uint64_t | [totalPhysicalSize](#a849fc4f4003716b3397613c9e3e42a74)<br>Total size of physical memory in bytes (may be less than size of installed physical memory, due to shared memory). |

<a name="details"></a>
## Detailed Description

Stores information about the current memory usage.

Definition at line [5349](final__platform__layer_8h_source#l05349) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="af7fc176989acb14f8a2b65f0b7778680"></a>
## freeCacheSize

```c
uint64_t fplMemoryInfos::freeCacheSize
```

Available size of the memory cache in bytes.

Definition at line [5359](final__platform__layer_8h_source#l05359) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a04138407969d5365a302b5b148cb6206"></a>
## freePageCount

```c
uint64_t fplMemoryInfos::freePageCount
```

Number of available memory pages.

Definition at line [5363](final__platform__layer_8h_source#l05363) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a9a7f8746b5fa5fccf4a3992673ad2a50"></a>
## freePhysicalSize

```c
uint64_t fplMemoryInfos::freePhysicalSize
```

Available physical memory in bytes.

Definition at line [5355](final__platform__layer_8h_source#l05355) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a01e84f33ad5accaa3798a1c709fe00f9"></a>
## installedPhysicalSize

```c
uint64_t fplMemoryInfos::installedPhysicalSize
```

Size of physical installed memory in bytes.

Definition at line [5351](final__platform__layer_8h_source#l05351) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ad1ae6cb23b36c6e51f54b4b7eecfa42b"></a>
## pageSize

```c
uint64_t fplMemoryInfos::pageSize
```

Page size in bytes.

Definition at line [5365](final__platform__layer_8h_source#l05365) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a3addc024ffec6c478212bba38dcb9a38"></a>
## totalCacheSize

```c
uint64_t fplMemoryInfos::totalCacheSize
```

Total size of memory cache in bytes.

Definition at line [5357](final__platform__layer_8h_source#l05357) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a955c41798d1b56d5d4b4c54627fed249"></a>
## totalPageCount

```c
uint64_t fplMemoryInfos::totalPageCount
```

Total number of memory pages.

Definition at line [5361](final__platform__layer_8h_source#l05361) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a849fc4f4003716b3397613c9e3e42a74"></a>
## totalPhysicalSize

```c
uint64_t fplMemoryInfos::totalPhysicalSize
```

Total size of physical memory in bytes (may be less than size of installed physical memory, due to shared memory).

Definition at line [5353](final__platform__layer_8h_source#l05353) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
