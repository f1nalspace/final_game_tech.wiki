This category contains functions for retrieving hardware information such as memory usage, CPU info, etc. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplARMCPUCapabilities](fplARMCPUCapabilities-Struct-Reference)<br>Container storing the capabilities of an ARM CPU. [More...](fplARMCPUCapabilities-Struct-Reference#details) |
| struct | [fplCPUCapabilities](fplCPUCapabilities-Struct-Reference)<br>Container storing the capabilities of a CPU. [More...](fplCPUCapabilities-Struct-Reference#details) |
| union | [fplCPUCapabilities::\[union\].__unnamed0__](fplCPUCapabilities-union-unnamed0-Union-Reference) |
| union | [fplCPUIDLeaf](fplCPUIDLeaf-Union-Reference)<br>Container representing the 4-registers for a CPU-Leaf (EAX, EBX, ECX, EDX). [More...](fplCPUIDLeaf-Union-Reference#details) |
| struct | [fplCPUIDLeaf::\[struct\].__unnamed0__](fplCPUIDLeaf-struct-unnamed0-Struct-Reference) |
| struct | [fplX86CPUCapabilities](fplX86CPUCapabilities-Struct-Reference)<br>Container storing the capabilities of an x86 CPU. [More...](fplX86CPUCapabilities-Struct-Reference#details) |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplCPUArchType](#ga986a48c00ecc1b8364552e0655f4a53a) { <br> [fplCPUArchType_Unknown](#gga986a48c00ecc1b8364552e0655f4a53aa9f4c055d772f829c976e12b7f2240ee4) , [fplCPUArchType_x86](#gga986a48c00ecc1b8364552e0655f4a53aac9d96b2e073f68e6b303c5da92f06c44) , [fplCPUArchType_x86_64](#gga986a48c00ecc1b8364552e0655f4a53aa7ccb058548f93ab95e99496d012f48f0) , [fplCPUArchType_x64](#gga986a48c00ecc1b8364552e0655f4a53aa0165cec1f3195d9506ec0c3b55e9733b) , <br> [fplCPUArchType_Arm32](#gga986a48c00ecc1b8364552e0655f4a53aa6f6726f28a33c719136dd69a36d92bf0) , [fplCPUArchType_Arm64](#gga986a48c00ecc1b8364552e0655f4a53aaa1e8fa1f6243415ceab3f5b65f1ab425) , [fplCPUArchType_First](#gga986a48c00ecc1b8364552e0655f4a53aa76c04930953c2e1a8b7746e4b2e20ddd) , [fplCPUArchType_Last](#gga986a48c00ecc1b8364552e0655f4a53aac1f9613f31c0e898cd836cd079eb736a) <br> }<br>An enumeration of architecture types. [More...](#ga986a48c00ecc1b8364552e0655f4a53a) |
| enum | [fplCPUCapabilitiesType](#gad4710b74944b08a2ee221a3496e8349a) { <br> [fplCPUCapabilitiesType_Unknown](#ggad4710b74944b08a2ee221a3496e8349aafab8c588c55aa0f8ae62aecab4afa388) , [fplCPUCapabilitiesType_X86](#ggad4710b74944b08a2ee221a3496e8349aa3f6f3b44d43d2c67e0829d42c358e615) , [fplCPUCapabilitiesType_ARM](#ggad4710b74944b08a2ee221a3496e8349aaeac50b5ac78aaed2356cb9c122db92b5) , [fplCPUCapabilitiesType_First](#ggad4710b74944b08a2ee221a3496e8349aab0ec2467c459fef0854bcd5ef0f0d9f3) , <br> [fplCPUCapabilitiesType_Last](#ggad4710b74944b08a2ee221a3496e8349aa29bee15011d859316e7281d5a8d46256) <br> }<br>An enumeration of CPU types. [More...](#gad4710b74944b08a2ee221a3496e8349a) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplCPUArchType](#ga986a48c00ecc1b8364552e0655f4a53a) | [fplCPUGetArchitecture](#gaa1a4bfbb5cc8f0572901e51fd7d32111) (void)<br>Gets the processor architecture type. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplCPUGetArchName](#ga48333cb72bc4761f77881fe0e9b69e54) (const [fplCPUArchType](#ga986a48c00ecc1b8364552e0655f4a53a) type)<br>Gets the string representation of the given architecture type. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplCPUGetCapabilities](#gac3e17bffe48c3ec8febb0d84866a66b5) ([fplCPUCapabilities](fplCPUCapabilities-Struct-Reference) \*outCaps)<br>Gets the capabilities of the processor. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplCPUGetCoreCount](#ga21b4ff0ce80e40afd30560b9d9a7db5c) (void)<br>Retrieves the total number of processor cores. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplCPUGetName](#ga5f6928cc5f0863881180867e20e3e1c9) (char \*destBuffer, const size_t maxDestBufferLen)<br>Retrieves the name of the processor. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplCPUID](#gaeafff5155a0e9ca4c338b6407c011b7e) (const uint32_t functionId, [fplCPUIDLeaf](fplCPUIDLeaf-Union-Reference) \*outLeaf)<br>Queries the x86 CPUID leaf register (EAX, EBX, ECX, EDX) for the given function id. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint64_t | [fplCPURDTSC](#ga6e7691697226740d02dc073d8786cc66) (void)<br>Reads the current time stamp counter (RDTSC). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint64_t | [fplCPUXCR0](#ga261e17cb2500976a606bf3a2911729ef) (void)<br>Gets the x86 extended control register for index zero. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplGetCPUCapabilitiesTypeName](#gad7884ae221d7f626b38743f95088d281) (const [fplCPUCapabilitiesType](#gad4710b74944b08a2ee221a3496e8349a) type)<br>Gets the name of the specified [fplCPUCapabilitiesType](#gad4710b74944b08a2ee221a3496e8349a). |

<a name="details"></a>
## Detailed Description

This category contains functions for retrieving hardware information such as memory usage, CPU info, etc.

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="ga986a48c00ecc1b8364552e0655f4a53a"></a>
## fplCPUArchType

```c
enum fplCPUArchType
```

An enumeration of architecture types.

| Name | Description |
|---|---|
| <a name="gga986a48c00ecc1b8364552e0655f4a53aa9f4c055d772f829c976e12b7f2240ee4"></a>fplCPUArchType_Unknown | Unknown architecture. |
| <a name="gga986a48c00ecc1b8364552e0655f4a53aac9d96b2e073f68e6b303c5da92f06c44"></a>fplCPUArchType_x86 | X86 architecture. |
| <a name="gga986a48c00ecc1b8364552e0655f4a53aa7ccb058548f93ab95e99496d012f48f0"></a>fplCPUArchType_x86_64 | X86 with 64-bit architecture. |
| <a name="gga986a48c00ecc1b8364552e0655f4a53aa0165cec1f3195d9506ec0c3b55e9733b"></a>fplCPUArchType_x64 | X64 only architecture. |
| <a name="gga986a48c00ecc1b8364552e0655f4a53aa6f6726f28a33c719136dd69a36d92bf0"></a>fplCPUArchType_Arm32 | ARM32 architecture. |
| <a name="gga986a48c00ecc1b8364552e0655f4a53aaa1e8fa1f6243415ceab3f5b65f1ab425"></a>fplCPUArchType_Arm64 | ARM64 architecture. |
| <a name="gga986a48c00ecc1b8364552e0655f4a53aa76c04930953c2e1a8b7746e4b2e20ddd"></a>fplCPUArchType_First | First [fplCPUArchType](#ga986a48c00ecc1b8364552e0655f4a53a). |
| <a name="gga986a48c00ecc1b8364552e0655f4a53aac1f9613f31c0e898cd836cd079eb736a"></a>fplCPUArchType_Last | Last [fplCPUArchType](#ga986a48c00ecc1b8364552e0655f4a53a). |

Definition at line [6139](final-platform-layer-h#l06139) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gad4710b74944b08a2ee221a3496e8349a"></a>
## fplCPUCapabilitiesType

```c
enum fplCPUCapabilitiesType
```

An enumeration of CPU types.

| Name | Description |
|---|---|
| <a name="ggad4710b74944b08a2ee221a3496e8349aafab8c588c55aa0f8ae62aecab4afa388"></a>fplCPUCapabilitiesType_Unknown | Unknown type. |
| <a name="ggad4710b74944b08a2ee221a3496e8349aa3f6f3b44d43d2c67e0829d42c358e615"></a>fplCPUCapabilitiesType_X86 | x86 type. |
| <a name="ggad4710b74944b08a2ee221a3496e8349aaeac50b5ac78aaed2356cb9c122db92b5"></a>fplCPUCapabilitiesType_ARM | ARM type. |
| <a name="ggad4710b74944b08a2ee221a3496e8349aab0ec2467c459fef0854bcd5ef0f0d9f3"></a>fplCPUCapabilitiesType_First | First [fplCPUCapabilitiesType](#gad4710b74944b08a2ee221a3496e8349a). |
| <a name="ggad4710b74944b08a2ee221a3496e8349aa29bee15011d859316e7281d5a8d46256"></a>fplCPUCapabilitiesType_Last | Last [fplCPUCapabilitiesType](#gad4710b74944b08a2ee221a3496e8349a). |

Definition at line [6163](final-platform-layer-h#l06163) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="gaa1a4bfbb5cc8f0572901e51fd7d32111"></a>
## fplCPUGetArchitecture()

```c
fpl_platform_api fplCPUArchType fplCPUGetArchitecture ( void )
```

Gets the processor architecture type.

> **Returns:** Returns the processor architecture enumeration value
> 
> [fplCPUArchType](#ga986a48c00ecc1b8364552e0655f4a53a)
> .

> **See also:** [Get CPU architecture](Query-Hardware-information#section_category_hardware_cpuarch)

<a name="ga48333cb72bc4761f77881fe0e9b69e54"></a>
## fplCPUGetArchName()

```c
fpl_common_api const char * fplCPUGetArchName ( const fplCPUArchType type)
```

Gets the string representation of the given architecture type.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | type | The enumeration value [fplCPUArchType](#ga986a48c00ecc1b8364552e0655f4a53a). |

> **Returns:** Returns a string for the given architecture type.

> **See also:** [Get CPU architecture](Query-Hardware-information#section_category_hardware_cpuarch)

<a name="gac3e17bffe48c3ec8febb0d84866a66b5"></a>
## fplCPUGetCapabilities()

```c
fpl_common_api bool fplCPUGetCapabilities ( fplCPUCapabilities * outCaps)
```

Gets the capabilities of the processor.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outCaps | Reference to the target structure [fplCPUCapabilities](fplCPUCapabilities-Struct-Reference). |

> **Returns:** Returns true when the capabilities could be retrieved, false otherwise.

> **See also:** [Query CPU Capabilities](Query-Hardware-information#section_category_hardware_cpucaps)

<a name="ga21b4ff0ce80e40afd30560b9d9a7db5c"></a>
## fplCPUGetCoreCount()

```c
fpl_platform_api size_t fplCPUGetCoreCount ( void )
```

Retrieves the total number of processor cores.

> **Returns:** Returns the total number of processor cores.

> **See also:** [Get number of CPU-Cores](Query-Hardware-information#section_category_hardware_corecount)

<a name="ga5f6928cc5f0863881180867e20e3e1c9"></a>
## fplCPUGetName()

```c
fpl_common_api size_t fplCPUGetName ( char * destBuffer, const size_t maxDestBufferLen )
```

Retrieves the name of the processor.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | destBuffer | Reference to the destination character buffer. |
| \[in\] | maxDestBufferLen | The max length of the destination character buffer. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator.

> **See also:** [Get the CPU Name](Query-Hardware-information#section_category_hardware_cpuname)

<a name="gaeafff5155a0e9ca4c338b6407c011b7e"></a>
## fplCPUID()

```c
fpl_common_api bool fplCPUID ( const uint32_t functionId, fplCPUIDLeaf * outLeaf )
```

Queries the x86 CPUID leaf register (EAX, EBX, ECX, EDX) for the given function id.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | functionId | The CPUID function id. |
| \[out\] | outLeaf | Reference to the target structure [fplCPUIDLeaf](fplCPUIDLeaf-Union-Reference). |

> **Returns:** Returns true when CPUID is supported and the leaf was successfully updated, false otherwise.

> **Warning:** This function works on X86 architectures only.

<a name="ga6e7691697226740d02dc073d8786cc66"></a>
## fplCPURDTSC()

```c
fpl_common_api uint64_t fplCPURDTSC ( void )
```

Reads the current time stamp counter (RDTSC).

> **Returns:** Returns the number of cycles since the system start or zero for non-x86 architectures.

> **Warning:** This function works on X86 architectures only.

<a name="ga261e17cb2500976a606bf3a2911729ef"></a>
## fplCPUXCR0()

```c
fpl_common_api uint64_t fplCPUXCR0 ( void )
```

Gets the x86 extended control register for index zero.

> **Returns:** Returns the extended control register on x86 or zero for non-x86 architectures.

> **Warning:** This function works on X86 architectures only!

<a name="gad7884ae221d7f626b38743f95088d281"></a>
## fplGetCPUCapabilitiesTypeName()

```c
fpl_common_api const char * fplGetCPUCapabilitiesTypeName ( const fplCPUCapabilitiesType type)
```

Gets the name of the specified [fplCPUCapabilitiesType](#gad4710b74944b08a2ee221a3496e8349a).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | type | The [fplCPUCapabilitiesType](#gad4710b74944b08a2ee221a3496e8349a). |

> **Returns:** Returns the found name or
> 
> [fpl_null](final-platform-layer-h-File-Reference#a5802229fe609da01bab950248671c0ef)
> (const char\*).
