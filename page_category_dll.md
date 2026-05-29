# Using Dynamic Libraries

### Table of Contents

- [Loading a dynamic library](#section_category_dll_load)
- [Getting a procedure address](#section_category_dll_getprocaddr)

FPL has built-in support for loading dynamic libraries (.dll/.so).

# <a name="section_category_dll_load"></a> Loading a dynamic library

To load a dynamic library, such as .dll or .so you simply call [fplDynamicLibraryLoad()](group___dynamic_library#ga56aead256a219f5dd0b39683e8f3d9e4) with the name of the library or the full path.

```c
 libHandle;
if (("mylibrary.dll", &libHandle)) {
    // ... using the library

    // Unload it when you are done
    (&libHandle);
}
```

> **Note:** Call
> 
> [fplDynamicLibraryUnload()](group___dynamic_library#gac122599184fcc0229995b00c516be555)
> to unload a loaded library when you are done.

# <a name="section_category_dll_getprocaddr"></a> Getting a procedure address

To get a procedure address from a function inside a library, simply call [fplGetDynamicLibraryProc()](group___dynamic_library#gaa5afb0c6a194e73298f8e8eacc5ea141) .

```c
typedef int(fn_LengthSquared)(int a, int b);
 libHandle;
if (("mymathy.dll", &libHandle)) {
    // Get "LengthSquared" raw procedure address
    void *lenSqFuncRaw = (&libHandle, "LengthSquared");

    // Get "LengthSquared" casted procedure address
    fn_LengthSquared *lenSqFunc = (fn_LengthSquared *)(&libHandle, "LengthSquared");

    // Use the procedure like any function pointer
    int len = lenSqFunc(3, 6);

    // Unload it when you are done
    (&libHandle);
}
```
