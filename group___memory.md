# Memory functions

This category contains functions for allocating/manipulating memory. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplMemoryBlock](structfpl_memory_block)<br>Stores properties that represents any block of memory. [More...](structfpl_memory_block#details) |
| struct | [fplMemoryInfos](structfpl_memory_infos)<br>Stores information about the current memory usage. [More...](structfpl_memory_infos#details) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void \* | [fplMemoryAlignedAllocate](#gad9b4dd8af82117eba625e882362658e7) (const size_t size, const size_t alignment)<br>Allocates aligned memory from the operating system by the given alignment. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplMemoryAlignedFree](#gafca5b7ff26433c6b6ada73f645cd53fb) (void \*ptr)<br>Releases the aligned memory allocated from the operating system. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void \* | [fplMemoryAllocate](#ga6cba67b0ebe05c7abc634e5dcdb94228) (const size_t size)<br>Allocates memory from the operating system by the given size, that is aligned to the operating systems page-size (most common is 64 KB). |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplMemoryClear](#gac0526e99e24586957820825f3e6ec0cd) (void \*mem, const size_t size)<br>Clears the given memory by the given size to zero. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplMemoryCopy](#ga454074bf3007acf3f5fd82e5a7c698fe) (const void \*sourceMem, const size_t sourceSize, void \*targetMem)<br>Copies the given source memory with its length to the target memory. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplMemoryFree](#gabf99bcf2f06d74e36201bd3ffc5a46f4) (void \*ptr)<br>Releases the memory allocated from the operating system. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplMemoryGetUsage](#ga6955f856bb168603e9ab8ab31266fbba) ([fplMemoryInfos](structfpl_memory_infos) \*outInfos)<br>Retrieves the current system memory usage. |
| [fpl_common_api](group___storage_class_idents#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplMemorySet](#ga7aa2afbc6d4e6fb6d519a64823d4b3ad) (void \*mem, const uint8_t value, const size_t size)<br>Sets the given memory by the given size to the given value. |

<a name="details"></a>
## Detailed Description

This category contains functions for allocating/manipulating memory.

<a name="doc-func-members"></a>
## Function Documentation

<a name="gad9b4dd8af82117eba625e882362658e7"></a>
## fplMemoryAlignedAllocate()

```c
fpl_common_api void * fplMemoryAlignedAllocate ( const size_t size, const size_t alignment )
```

Allocates aligned memory from the operating system by the given alignment.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | size | The size amount in bytes. |
| \[in\] | alignment | The alignment in bytes (must be a power-of-two). |

> **Returns:** Reference to the new allocated aligned memory.

> **Note:** The memory is guaranteed to be initialized to zero.

This function can be called without the platform to be initialized.

> **See also:** [Allocate custom aligned (n)-bytes of memory](page_category_memory_handling#subsection_category_memory_handling_aligned_allocate)

<a name="gafca5b7ff26433c6b6ada73f645cd53fb"></a>
## fplMemoryAlignedFree()

```c
fpl_common_api void fplMemoryAlignedFree ( void * ptr)
```

Releases the aligned memory allocated from the operating system.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | ptr | Reference to the aligned allocated memory. |

> **Warning:** This should never be called with a not-aligned memory reference! For freeing not-aligned memory, use
> 
> [fplMemoryFree()](#gabf99bcf2f06d74e36201bd3ffc5a46f4)
> instead.

> **Note:** This function can be called without the platform to be initialized.

> **See also:** [Free aligned memory](page_category_memory_handling#subsection_category_memory_handling_aligned_free)

<a name="ga6cba67b0ebe05c7abc634e5dcdb94228"></a>
## fplMemoryAllocate()

```c
fpl_platform_api void * fplMemoryAllocate ( const size_t size)
```

Allocates memory from the operating system by the given size, that is aligned to the operating systems page-size (most common is 64 KB).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | size | The size to be allocated in bytes. |

> **Returns:** Reference to the newly allocated memory.

> **Warning:** Alignment is not ensured here, the OS decides how to handle this. If you want to force a specific alignment use
> 
> [fplMemoryAlignedAllocate()](#gad9b4dd8af82117eba625e882362658e7)
> instead.

> **Note:** The memory is guaranteed to be initialized to zero.

This function can be called without the platform to be initialized.

> **See also:** [Allocate (n)-bytes of memory](page_category_memory_handling#subsection_category_memory_handling_normal_allocate)

<a name="gac0526e99e24586957820825f3e6ec0cd"></a>
## fplMemoryClear()

```c
fpl_common_api void fplMemoryClear ( void * mem, const size_t size )
```

Clears the given memory by the given size to zero.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | mem | Reference to the target memory. |
| \[in\] | size | The number of bytes to be cleared to zero (size_t). |

> **See also:** [Clear (n)-bytes of memory](page_category_memory_handling#subsection_category_memory_handling_ops_clear)

<a name="ga454074bf3007acf3f5fd82e5a7c698fe"></a>
## fplMemoryCopy()

```c
fpl_common_api void fplMemoryCopy ( const void * sourceMem, const size_t sourceSize, void * targetMem )
```

Copies the given source memory with its length to the target memory.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | sourceMem | Reference to the source memory to copy from. |
| \[in\] | sourceSize | The size in bytes to be copied. |
| \[out\] | targetMem | Reference to the target memory to copy into. |

> **See also:** [Copy (n)-bytes of memory to another memory location](page_category_memory_handling#subsection_category_memory_handling_ops_copy)

<a name="gabf99bcf2f06d74e36201bd3ffc5a46f4"></a>
## fplMemoryFree()

```c
fpl_platform_api void fplMemoryFree ( void * ptr)
```

Releases the memory allocated from the operating system.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | ptr | Reference to the allocated memory. |

> **Warning:** This should never be called with an aligned memory reference! For freeing aligned memory, use
> 
> [fplMemoryAlignedFree()](#gafca5b7ff26433c6b6ada73f645cd53fb)
> instead.

> **Note:** This function can be called without the platform to be initialized.

> **See also:** [Free memory](page_category_memory_handling#section_category_memory_normal_free)

<a name="ga6955f856bb168603e9ab8ab31266fbba"></a>
## fplMemoryGetUsage()

```c
fpl_platform_api bool fplMemoryGetUsage ( fplMemoryInfos * outInfos)
```

Retrieves the current system memory usage.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outInfos | Reference to the target structure [fplMemoryInfos](structfpl_memory_infos). |

> **Returns:** Returns true when the memory info was retrieved, false otherwise.

> **See also:** [Query memory state](page_category_hardware#section_category_hardware_memstate)

<a name="ga7aa2afbc6d4e6fb6d519a64823d4b3ad"></a>
## fplMemorySet()

```c
fpl_common_api void fplMemorySet ( void * mem, const uint8_t value, const size_t size )
```

Sets the given memory by the given size to the given value.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | mem | Reference to the target memory. |
| \[in\] | value | The value to be set. |
| \[in\] | size | The number of bytes to be set. |

> **See also:** [Overwrite (n)-bytes of memory with a given value](page_category_memory_handling#subsection_category_memory_handling_ops_set)
