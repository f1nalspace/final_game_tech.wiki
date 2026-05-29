# Query Hardware information

### Table of Contents

- [Get number of CPU-Cores](#section_category_hardware_corecount)
- [Get CPU architecture](#section_category_hardware_cpuarch)
- [Get the CPU Name](#section_category_hardware_cpuname)
- [Query memory state](#section_category_hardware_memstate)
- [Query CPU Capabilities](#section_category_hardware_cpucaps)

FPL provides a couple of functions for retrieving hardware information, such as CPU &amp; memory infos, etc.

# <a name="section_category_hardware_corecount"></a> Get number of CPU-Cores

You can retrieve the number of processor cores by calling [fplCPUGetCoreCount()](group___hardware#ga21b4ff0ce80e40afd30560b9d9a7db5c) .

```c
size_t coreCount = ();
// Do something with the core count
```

> **Note:** Hyperthreads will be included as well, so on a typical 4-core HT CPU, this function will return eight cores.

# <a name="section_category_hardware_cpuarch"></a> Get CPU architecture

You can query the CPU architecture type by calling [fplCPUGetArchitecture()](group___hardware#gaa1a4bfbb5cc8f0572901e51fd7d32111) . This will return a [fplCPUArchType](group___hardware#ga986a48c00ecc1b8364552e0655f4a53a) value, which you can use to test for different architecture types. Use [fplCPUGetArchName()](group___hardware#ga48333cb72bc4761f77881fe0e9b69e54) to convert a [fplCPUArchType](group___hardware#ga986a48c00ecc1b8364552e0655f4a53a) into a string.

```c
 cpuArch = ();
if (cpuArch == ) {
    // Do something on a ARM-64 CPU
}

// or just print it out
const char *cpuArchString = (cpuArch);
("CPU Architecture: %s\n", cpuArchString);
```

# <a name="section_category_hardware_cpuname"></a> Get the CPU Name

You can query the CPU name by calling [fplCPUGetName()](group___hardware#ga5f6928cc5f0863881180867e20e3e1c9) .

```c
// Print out the CPU-Name
char nameBuffer[1024];
(nameBuffer, (nameBuffer));
("CPU Name: %s\n", nameBuffer);
```

# <a name="section_category_hardware_memstate"></a> Query memory state

With [fplMemoryGetUsage()](group___memory#ga6955f856bb168603e9ab8ab31266fbba) you can query the current memory state. This includes the size of the physical memory, the current memory usage, and more. See [fplMemoryInfos](structfpl_memory_infos) for more details.

```c
 memInfos = ;
if ((&memInfos)) {
    ("%llu of %llu physical memory is available.\n", memInfos., memInfos.);
}
```

# <a name="section_category_hardware_cpucaps"></a> Query CPU Capabilities

Use the [fplCPUGetCapabilities()](group___hardware#gac3e17bffe48c3ec8febb0d84866a66b5) to retrieve a full set of available processor capabilities, like MMX/SSE/AVX support, etc.

```c
 caps = ;
if ((&caps)) {
    if (caps..) {
        // Do something when the x86 CPU supports SSE2 - this should be true, on most modern x86 CPUs.
    }
}
```
