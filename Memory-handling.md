### Table of Contents

- [Default/Unaligned memory allocation](#section_category_memory_handling_normal)
  - [Allocate (n)-bytes of memory](#subsection_category_memory_handling_normal_allocate)
  - [Free memory](#section_category_memory_normal_free)
  - [Data layout of default/unaligned memory](#subsection_category_memory_handling_normal_datalayout)
- [Custom aligned memory allocation](#section_category_memory_handling_aligned)
  - [Allocate custom aligned (n)-bytes of memory](#subsection_category_memory_handling_aligned_allocate)
  - [Free aligned memory](#subsection_category_memory_handling_aligned_free)
  - [Data layout of aligned memory](#subsection_category_memory_handling_aligned_datalayout)
- [Memory operations](#section_category_memory_handling_ops)
  - [Clear (n)-bytes of memory](#subsection_category_memory_handling_ops_clear)
  - [Overwrite (n)-bytes of memory with a given value](#subsection_category_memory_handling_ops_set)
  - [Copy (n)-bytes of memory to another memory location](#subsection_category_memory_handling_ops_copy)
- [Useful macro functions](#section_category_memory_handling_macrofuncs)

FPL provides a couple of functions to allocate/set/clear memory for you.

You are free to use it as you like, but you can use malloc(), free() as well if you want to.

# <a name="section_category_memory_handling_normal"></a> Default/Unaligned memory allocation

## <a name="subsection_category_memory_handling_normal_allocate"></a> Allocate (n)-bytes of memory

To allocate a block of contiguous memory, you simply call [fplMemoryAllocate()](Memory-functions#ga6cba67b0ebe05c7abc634e5dcdb94228) with the number of bytes you want to allocate.

This will return a pointer you can start to write into.

```c
// Allocate 4MB of memory
void *myMemory = ((4));
// ...

// or you can allocate the type directly

// Allocate a bunch of int's
int *intArray = (int *)(sizeof(int) * 100000);
intArray[0] = 42;
// ...
```

> **Note:** This function does nothing more than calling the proper operating-system function such as
> 
> **VirtualAlloc()**
> or
> 
> **mmap()**
> .

> **Attention:** The memory is not guaranteed to be aligned, but depending on the OS it may be aligned to something.

> **Warning:** Do not write before this pointer, otherwise, you may overwrite meta-information required for releasing the memory later on.

## <a name="section_category_memory_normal_free"></a> Free memory

To free memory, you simply call [fplMemoryFree()](Memory-functions#gabf99bcf2f06d74e36201bd3ffc5a46f4) with the base pointer of your memory, and that's it.

```c
// Free a memory block allocated by fplMemoryAllocate
(myMemory);
```

> **Warning:** Do not call this function with a pointer allocated from
> 
> [fplMemoryAlignedAllocate()](Memory-functions#gad9b4dd8af82117eba625e882362658e7)
> , otherwise, you will corrupt memory!

## <a name="subsection_category_memory_handling_normal_datalayout"></a> Data layout of default/unaligned memory

Here you can see the full data-layout for a default/unaligned memory block:

| 0 or 4/8 bytes for x86/x64 | 0 or 4/8 bytes for x86/x64 | n-bytes |
|---|---|---|
| **Optional size of the entire memory block** | **Optional padding** | **Memory of the data** |

> **Note:** On Linux/Unix the size and small padding are stored before the actual data, because
> 
> **munmap()**
> requires a size as a parameter as well.

# <a name="section_category_memory_handling_aligned"></a> Custom aligned memory allocation

## <a name="subsection_category_memory_handling_aligned_allocate"></a> Allocate custom aligned (n)-bytes of memory

To allocate a **custom aligned** block of contiguous memory, you simply call [fplMemoryAlignedAllocate()](Memory-functions#gad9b4dd8af82117eba625e882362658e7) with the number of bytes you want to allocate and the custom alignment.

This will return a guaranteed aligned pointer you can start to write into.

```c
// Allocate a bunch of 4x4 matrices aligned by 16-bytes
typedef struct Mat4f {
    float m[16];
} Vec4f;
Mat4f *matrices = (Mat4f *)(sizeof(Mat4f) * 128, 16);
// ...
```

> **Note:** The size of the memory block may be greater than the size you requested, due to alignment padding and meta-information.

> **Attention:** The alignment parameter must be a power-of-two based value, otherwise, the function will fail.

> **Warning:** Do not write before this pointer, otherwise you will overwrite meta-information required for releasing the memory later on.

## <a name="subsection_category_memory_handling_aligned_free"></a> Free aligned memory

To free aligned memory you simply call [fplMemoryAlignedFree()](Memory-functions#gafca5b7ff26433c6b6ada73f645cd53fb) with the base pointer of your aligned memory and that's it.

> **Warning:** Do not call this function with a pointer allocated from
> 
> [fplMemoryAllocate()](Memory-functions#ga6cba67b0ebe05c7abc634e5dcdb94228)
> , otherwise, you will corrupt memory!

## <a name="subsection_category_memory_handling_aligned_datalayout"></a> Data layout of aligned memory

Here you can see the full data-layout for an aligned memory block:

| 4/8 bytes for x86/x64 | Alignment \* 2 bytes | n-bytes |
|---|---|---|
| **Address of the base-pointer** | **Alignment padding** | [Data layout](#subsection_category_memory_handling_normal_datalayout) |

# <a name="section_category_memory_handling_ops"></a> Memory operations

## <a name="subsection_category_memory_handling_ops_clear"></a> Clear (n)-bytes of memory

Call [fplMemoryClear()](Memory-functions#gac0526e99e24586957820825f3e6ec0cd) to clear a memory block starting from the base-pointer with a given size.

```c
// Clear 4-KB of memory to zero, starting by the given memory address
(myMemory, 4096);

// or

// Clear a struct
(myStructPtr, sizeof(*myStructPtr));

// or

// Clear a fixed sized array
(myArray, sizeof(myArray));
```

> **Note:** This operation is executed in 8-bytes, 4-bytes, 2-bytes sized chunks to improve performance.

## <a name="subsection_category_memory_handling_ops_set"></a> Overwrite (n)-bytes of memory with a given value

Call [fplMemorySet()](Memory-functions#ga7aa2afbc6d4e6fb6d519a64823d4b3ad) to overwrite a memory block starting from the base-pointer with a given size and the given value.

```c
// Overwrites 1000 bytes of memory with a 8-bit value
(myMemory, 0xAB, 1000);
```

> **Note:** This operation is executed in 8-bytes, 4-bytes, 2-bytes sized chunks to improve performance.

## <a name="subsection_category_memory_handling_ops_copy"></a> Copy (n)-bytes of memory to another memory location

To copy (n)-bytes of memory you simply call [fplMemoryCopy()](Memory-functions#ga454074bf3007acf3f5fd82e5a7c698fe) with the source and destination pointer and the number of bytes you want to copy.

```c
// Copy parts of memory into another memory
// void *destMemory was already allocated before
size_t numberOfBytesToCopy = (10);
(sourceMemory, numberOfBytesToCopy, destMemory);
```

> **Note:** This operation is executed in 8-bytes, 4-bytes, 2-bytes sized chunks to improve performance.

# <a name="section_category_memory_handling_macrofuncs"></a> Useful macro functions

FPL provides a few macro functions useful for dealing with memory:

| Name | What it does |
|---|---|
| [fplZeroInit](Function-macros#gaa099a79def64aded809d64b6229da258) | Initializes a struct with zero |
| [fplStructInit](Function-macros#gae0dac5cd6fe22fbb3c5bcc3995c86631) | Initializes a struct with values |
| [fplStructSet](Function-macros#ga281ac99115f513be9d3adee5182f42f2) | Overwrites a struct with the given value |
| [fplStructField](Function-macros#gab1e2766762a88dfd8d0edac3c2456399) | Defines a single field in a struct |
| [fplClearStruct](Function-macros#gae341d91e1bf53d4c3f8161d3f9f63b1d) | Clears the given struct pointer to zero |
| [fplCopyStruct](Function-macros#gaa746a22e1fdc6666968fc4869f882d7a) | Copies the source struct data into the destination pointer |
| [fplArrayCount](Function-macros#gaae82828a7fd130efea547f92918d09a5) | Returns the number of elements in fixed sized array |
| [fplOffsetOf](Function-macros#gaefe0f68fda5563aa057f2fecc1901296) | Returns the byte-offset to a field in a struct |
| [fplGetAlignmentOffset](Function-macros#gacb2e59506608484407d4595af4502ed4) | Returns the offset needed to satisfy an alignment boundary |
| [fplGetAlignedSize](Function-macros#ga866a76b3d7512413b318b82e6b1ae7e6) | Extends a size to satisfy an alignment boundary |
| [fplIsAligned](Function-macros#ga6e987be8ed176e55bf75e8daf72ec960) | Returns true when a pointer address is aligned |
| [fplStackAllocate](Function-macros#ga05bbf248fbaff2ef125ee38285003072) | Allocates the given number of bytes on the stack |
| [fplKiloBytes](Function-macros#ga55f9076e6a150eb5f9d47333aa560a89) | Converts the given kilobytes value into bytes |
| [fplMegaBytes](Function-macros#gab8fc6f1faa8b36136a6fe3c49a9e0937) | Converts the given megabytes value into bytes |
| [fplGigaBytes](Function-macros#ga0d963ecb71e89828502c0c61ccf13973) | Converts the given gigabytes value into bytes |
| [fplTeraBytes](Function-macros#gaa2716818bb412e621f13d2347fda2f8f) | Converts the given terabytes value into bytes |
