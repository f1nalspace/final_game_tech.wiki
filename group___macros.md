# Function macros

This category contains several useful macro functions. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| union | [fplEndianess](unionfpl_endianess)<br>Byte-order probe union that overlays a 32-bit integer with its raw bytes. [More...](unionfpl_endianess#details) |

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [FPL_NOT_IMPLEMENTED](#ga4d53ab9cdf56d440de4cb631dc5682ce)<br>Crashes the application via a null-pointer write. |
| #define | [fplArrayCount](#gaae82828a7fd130efea547f92918d09a5)(arr)<br>Returns the element count from a static array. |
| #define | [fplClearStruct](#gae341d91e1bf53d4c3f8161d3f9f63b1d)(ptr)<br>Clears the given struct pointer to zero. |
| #define | [fplCopyStruct](#gaa746a22e1fdc6666968fc4869f882d7a)(src, dst)<br>Copies the given source struct into the destination struct. |
| #define | [fplGetAlignedSize](#ga866a76b3d7512413b318b82e6b1ae7e6)(size, alignment)<br>Returns the given size, extended to satisfy the given alignment boundary. |
| #define | [fplGetAlignmentOffset](#gacb2e59506608484407d4595af4502ed4)(value, alignment)<br>Returns the offset for the value to satisfy the given alignment boundary. |
| #define | [fplGetEndianess32](#ga9c830376f54aff6b43de8186046a5723)()<br>Returns the unsigned 32-bit integer value that represents the current platform endianness, built from the byte sequence (0, 1, 2, 3). |
| #define | [fplGigaBytes](#ga0d963ecb71e89828502c0c61ccf13973)(value)<br>Returns the number of bytes for the given gigabytes. |
| #define | [fplIsAligned](#ga6e987be8ed176e55bf75e8daf72ec960)(ptr, alignment)<br>Returns true when the given pointer address is aligned to the given alignment. |
| #define | [fplIsBigEndian](#ga5dd20223fd9ddd6e16e885da7d432322)()<br>Gets a value indicating whether the current platform is big-endian or not. |
| #define | [fplIsBitSet](#ga123440fcbca265c2360ccd2b71db8ccc)(value, bit)<br>Returns true when the given value has the given bit set. |
| #define | [fplIsLittleEndian](#ga8b9d0389253464767dde6dab50b79299)()<br>Gets a value indicating whether the current platform is little-endian or not. |
| #define | [fplIsMaskSet](#ga622f9580c54c8adcaaa641f0e3627184)(value, mask)<br>Returns true when the given mask is set in the value. |
| #define | [fplIsPowerOfTwo](#ga0b7353a712b0309d0541567a386fa7bd)(value)<br>Returns true when the given value is a power of two. |
| #define | [fplKiloBytes](#ga55f9076e6a150eb5f9d47333aa560a89)(value)<br>Returns the number of bytes for the given kilobytes. |
| #define | [fplMax](#ga38d26a9ba137a62bc19a8e9cc90f04d1)(a, b)<br>Returns the biggest value of A and B. |
| #define | [fplMegaBytes](#gab8fc6f1faa8b36136a6fe3c49a9e0937)(value)<br>Returns the number of bytes for the given megabytes. |
| #define | [fplMin](#ga03ee39d20d4deae79089153b69364440)(a, b)<br>Returns the smallest value of A and B. |
| #define | [fplOffsetOf](#gaefe0f68fda5563aa057f2fecc1901296)(type, field)<br>Returns the offset in bytes for the specified structure type and field name. |
| #define | [fplStackAllocate](#ga05bbf248fbaff2ef125ee38285003072)(size)<br>Manually allocate the number of specified bytes of memory on the stack. |
| #define | [fplStructField](#gab1e2766762a88dfd8d0edac3c2456399)<br>Defines a single field in a struct. |
| #define | [fplStructInit](#gae0dac5cd6fe22fbb3c5bcc3995c86631)<br>Initializes a struct by the given type. |
| #define | [fplStructSet](#ga281ac99115f513be9d3adee5182f42f2)<br>Overwrites the value of the given struct to a new value. |
| #define | [fplTeraBytes](#gaa2716818bb412e621f13d2347fda2f8f)(value)<br>Returns the number of bytes for the given terabytes. |
| #define | [fplZeroInit](#gaa099a79def64aded809d64b6229da258)<br>Initializes a struct to zero. |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplEndianessType](#ga3344df8a11da6a662f52e38701a0aa4e) { [fplEndianessType_Little](#gga3344df8a11da6a662f52e38701a0aa4eacec01c7ba5d81f9548a68dcb14e39ab7) , [fplEndianessType_Big](#gga3344df8a11da6a662f52e38701a0aa4eab4b89224ff21bf62dc4dcf5402d3d359) }<br>Sentinel values used to detect the byte order of the host platform at runtime. [More...](#ga3344df8a11da6a662f52e38701a0aa4e) |

<a name="details"></a>
## Detailed Description

This category contains several useful macro functions.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="ga4d53ab9cdf56d440de4cb631dc5682ce"></a>
## FPL_NOT_IMPLEMENTED

```c
#define FPL_NOT_IMPLEMENTED
```

Crashes the application via a null-pointer write.

Marks code paths that are not implemented.

Definition at line [3293](final__platform__layer_8h_source#l03293) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gaae82828a7fd130efea547f92918d09a5"></a>
## fplArrayCount

```c
#define fplArrayCount ( arr)
```

Returns the element count from a static array.

This should ideally produce a compile error when passing a pointer to it.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | arr | Array to count elements. |

> **Returns:** Element count.

Definition at line [3513](final__platform__layer_8h_source#l03513) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gae341d91e1bf53d4c3f8161d3f9f63b1d"></a>
## fplClearStruct

```c
#define fplClearStruct ( ptr)
```

Clears the given struct pointer to zero.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | ptr | Pointer to the struct. |

Definition at line [3486](final__platform__layer_8h_source#l03486) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gaa746a22e1fdc6666968fc4869f882d7a"></a>
## fplCopyStruct

```c
#define fplCopyStruct ( src, dst )
```

Copies the given source struct into the destination struct.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | src | Source struct pointer. |
| \[out\] | dst | Destination struct pointer. |

Definition at line [3494](final__platform__layer_8h_source#l03494) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga866a76b3d7512413b318b82e6b1ae7e6"></a>
## fplGetAlignedSize

```c
#define fplGetAlignedSize ( size, alignment )
```

Returns the given size, extended to satisfy the given alignment boundary.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | size | Size to align. |
| \[in\] | alignment | Alignment boundary. |

> **Returns:** Aligned size.

Definition at line [3358](final__platform__layer_8h_source#l03358) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gacb2e59506608484407d4595af4502ed4"></a>
## fplGetAlignmentOffset

```c
#define fplGetAlignmentOffset ( value, alignment )
```

Returns the offset for the value to satisfy the given alignment boundary.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | Value to align. |
| \[in\] | alignment | Alignment boundary. |

> **Returns:** Offset to satisfy the alignment boundary.

Definition at line [3349](final__platform__layer_8h_source#l03349) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga9c830376f54aff6b43de8186046a5723"></a>
## fplGetEndianess32

```c
#define fplGetEndianess32 ( )
```

Returns the unsigned 32-bit integer value that represents the current platform endianness, built from the byte sequence (0, 1, 2, 3).

> **Returns:** Unsigned 32-bit integer endianness probe value.

Definition at line [3479](final__platform__layer_8h_source#l03479) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga0d963ecb71e89828502c0c61ccf13973"></a>
## fplGigaBytes

```c
#define fplGigaBytes ( value)
```

Returns the number of bytes for the given gigabytes.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | Value in gigabytes. |

> **Returns:** Number of bytes.

Definition at line [3408](final__platform__layer_8h_source#l03408) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga6e987be8ed176e55bf75e8daf72ec960"></a>
## fplIsAligned

```c
#define fplIsAligned ( ptr, alignment )
```

Returns true when the given pointer address is aligned to the given alignment.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | ptr | Pointer to check. |
| \[in\] | alignment | Alignment boundary. |

> **Returns:** True if the pointer is aligned, false otherwise.

Definition at line [3367](final__platform__layer_8h_source#l03367) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga5dd20223fd9ddd6e16e885da7d432322"></a>
## fplIsBigEndian

```c
#define fplIsBigEndian ( )
```

Gets a value indicating whether the current platform is big-endian or not.

> **Returns:** Returns true if the platform is big-endian, false otherwise.

Definition at line [3465](final__platform__layer_8h_source#l03465) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga123440fcbca265c2360ccd2b71db8ccc"></a>
## fplIsBitSet

```c
#define fplIsBitSet ( value, bit )
```

Returns true when the given value has the given bit set.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | Value to check. |
| \[in\] | bit | Bit position to check. |

> **Returns:** True if the bit is set, false otherwise.

Definition at line [3384](final__platform__layer_8h_source#l03384) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga8b9d0389253464767dde6dab50b79299"></a>
## fplIsLittleEndian

```c
#define fplIsLittleEndian ( )
```

Gets a value indicating whether the current platform is little-endian or not.

> **Returns:** Returns true if the platform is little-endian, false otherwise.

Definition at line [3472](final__platform__layer_8h_source#l03472) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga622f9580c54c8adcaaa641f0e3627184"></a>
## fplIsMaskSet

```c
#define fplIsMaskSet ( value, mask )
```

Returns true when the given mask is set in the value.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | Value to check. |
| \[in\] | mask | Bit mask to check. |

> **Returns:** True if the mask is set, false otherwise.

Definition at line [3425](final__platform__layer_8h_source#l03425) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga0b7353a712b0309d0541567a386fa7bd"></a>
## fplIsPowerOfTwo

```c
#define fplIsPowerOfTwo ( value)
```

Returns true when the given value is a power of two.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | Value to check. |

> **Returns:** True if the value is a power of two, false otherwise.

Definition at line [3375](final__platform__layer_8h_source#l03375) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga55f9076e6a150eb5f9d47333aa560a89"></a>
## fplKiloBytes

```c
#define fplKiloBytes ( value)
```

Returns the number of bytes for the given kilobytes.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | Value in kilobytes. |

> **Returns:** Number of bytes.

Definition at line [3392](final__platform__layer_8h_source#l03392) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga38d26a9ba137a62bc19a8e9cc90f04d1"></a>
## fplMax

```c
#define fplMax ( a, b )
```

Returns the biggest value of A and B.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | a | First value. |
| \[in\] | b | Second value. |

> **Returns:** Biggest value.

Definition at line [3540](final__platform__layer_8h_source#l03540) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gab8fc6f1faa8b36136a6fe3c49a9e0937"></a>
## fplMegaBytes

```c
#define fplMegaBytes ( value)
```

Returns the number of bytes for the given megabytes.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | Value in megabytes. |

> **Returns:** Number of bytes.

Definition at line [3400](final__platform__layer_8h_source#l03400) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga03ee39d20d4deae79089153b69364440"></a>
## fplMin

```c
#define fplMin ( a, b )
```

Returns the smallest value of A and B.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | a | First value. |
| \[in\] | b | Second value. |

> **Returns:** Smallest value.

Definition at line [3531](final__platform__layer_8h_source#l03531) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gaefe0f68fda5563aa057f2fecc1901296"></a>
## fplOffsetOf

```c
#define fplOffsetOf ( type, field )
```

Returns the offset in bytes for the specified structure type and field name.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | type | Structure type. |
| \[in\] | field | Field name. |

> **Returns:** Offset in bytes.

Definition at line [3522](final__platform__layer_8h_source#l03522) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga05bbf248fbaff2ef125ee38285003072"></a>
## fplStackAllocate

```c
#define fplStackAllocate ( size)
```

Manually allocate the number of specified bytes of memory on the stack.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | size | Number of bytes to allocate. |

> **Returns:** A pointer to the start of the stack memory.

> **Note:** Use this very carefully, as it may break stack memory!

Definition at line [3555](final__platform__layer_8h_source#l03555) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gab1e2766762a88dfd8d0edac3c2456399"></a>
## fplStructField

```c
#define fplStructField
```

Defines a single field in a struct.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | type | The identifier of the struct. |
| \[in\] | name | The name of the field. |
| \[in\] | ... | Value of the field from variable arguments. |

> **Returns:** The constructed field.

Definition at line [3340](final__platform__layer_8h_source#l03340) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gae0dac5cd6fe22fbb3c5bcc3995c86631"></a>
## fplStructInit

```c
#define fplStructInit
```

Initializes a struct by the given type.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | type | The identifier of the struct. |
| \[in\] | ... | Value of the struct from variable arguments without braces in between. |

> **Returns:** The initialized struct command.

Definition at line [3330](final__platform__layer_8h_source#l03330) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga281ac99115f513be9d3adee5182f42f2"></a>
## fplStructSet

```c
#define fplStructSet
```

Overwrites the value of the given struct to a new value.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
|  | \[in/out\] | ptr The reference to the output struct. |
| \[in\] | type | The identifier of the struct. |
| \[in\] | value | The new value that is written to the struct reference. |

Definition at line [3321](final__platform__layer_8h_source#l03321) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gaa2716818bb412e621f13d2347fda2f8f"></a>
## fplTeraBytes

```c
#define fplTeraBytes ( value)
```

Returns the number of bytes for the given terabytes.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | value | Value in terabytes. |

> **Returns:** Number of bytes.

Definition at line [3416](final__platform__layer_8h_source#l03416) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="gaa099a79def64aded809d64b6229da258"></a>
## fplZeroInit

```c
#define fplZeroInit
```

Initializes a struct to zero.

> **Returns:** The command that initializes a struct to zero, e.g. {0} or {}.

Definition at line [3312](final__platform__layer_8h_source#l03312) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="ga3344df8a11da6a662f52e38701a0aa4e"></a>
## fplEndianessType

```c
enum fplEndianessType
```

Sentinel values used to detect the byte order of the host platform at runtime.

| Name | Description |
|---|---|
| <a name="gga3344df8a11da6a662f52e38701a0aa4eacec01c7ba5d81f9548a68dcb14e39ab7"></a>fplEndianessType_Little | Little-endian type. |
| <a name="gga3344df8a11da6a662f52e38701a0aa4eab4b89224ff21bf62dc4dcf5402d3d359"></a>fplEndianessType_Big | Big-endian type. |

Definition at line [3435](final__platform__layer_8h_source#l03435) of file [final_platform_layer.h](final__platform__layer_8h_source).
