# Dynamic library loading

This category contains functions for loading dynamic libraries. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplDynamicLibraryHandle](structfpl_dynamic_library_handle)<br>Stores the internal handle to a dynamic library. [More...](structfpl_dynamic_library_handle#details) |
| union | [fplInternalDynamicLibraryHandle](unionfpl_internal_dynamic_library_handle)<br>Stores the library handle for any platform. [More...](unionfpl_internal_dynamic_library_handle#details) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplDynamicLibraryLoad](#ga56aead256a219f5dd0b39683e8f3d9e4) (const char \*libraryFilePath, [fplDynamicLibraryHandle](structfpl_dynamic_library_handle) \*outHandle)<br>Loads a dynamic library and returns if the load was successful or not. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplDynamicLibraryUnload](#gac122599184fcc0229995b00c516be555) ([fplDynamicLibraryHandle](structfpl_dynamic_library_handle) \*handle)<br>Unloads the loaded library and resets the handle to zero. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) void \* | [fplGetDynamicLibraryProc](#gaa5afb0c6a194e73298f8e8eacc5ea141) (const [fplDynamicLibraryHandle](structfpl_dynamic_library_handle) \*handle, const char \*name)<br>Returns the dynamic library procedure address for the given procedure name. |

<a name="details"></a>
## Detailed Description

This category contains functions for loading dynamic libraries.

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga56aead256a219f5dd0b39683e8f3d9e4"></a>
## fplDynamicLibraryLoad()

```c
fpl_platform_api bool fplDynamicLibraryLoad ( const char * libraryFilePath, fplDynamicLibraryHandle * outHandle )
```

Loads a dynamic library and returns if the load was successful or not.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | libraryFilePath | The path to the library with included file extension (.dll / .so). |
| \[out\] | outHandle | Reference to the output library handle [fplDynamicLibraryHandle](structfpl_dynamic_library_handle). |

> **Returns:** Returns true when the library was loaded successfully, false otherwise.

> **See also:** [Loading a dynamic library](page_category_dll#section_category_dll_load)

<a name="gac122599184fcc0229995b00c516be555"></a>
## fplDynamicLibraryUnload()

```c
fpl_platform_api void fplDynamicLibraryUnload ( fplDynamicLibraryHandle * handle)
```

Unloads the loaded library and resets the handle to zero.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | handle | Reference to the library handle [fplDynamicLibraryHandle](structfpl_dynamic_library_handle). |

> **See also:** [fplDynamicLibraryLoad](#ga56aead256a219f5dd0b39683e8f3d9e4)

<a name="gaa5afb0c6a194e73298f8e8eacc5ea141"></a>
## fplGetDynamicLibraryProc()

```c
fpl_platform_api void * fplGetDynamicLibraryProc ( const fplDynamicLibraryHandle * handle, const char * name )
```

Returns the dynamic library procedure address for the given procedure name.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | handle | Reference to the library handle [fplDynamicLibraryHandle](structfpl_dynamic_library_handle). |
| \[in\] | name | The name of the procedure. |

> **Returns:** Returns the procedure address for the given procedure name, or
> 
> [fpl_null](final__platform__layer_8h#a5802229fe609da01bab950248671c0ef)
> when the procedure is not found or the library is not loaded.

> **See also:** [Getting a procedure address](page_category_dll#section_category_dll_getprocaddr)
