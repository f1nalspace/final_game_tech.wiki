This category contains functions for retrieving and building paths. [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplChangeFileExtension](#ga4c92567cfcfdfdb913ed00272d0fbdac) (const char \*filePath, const char \*newFileExtension, char \*destPath, const size_t maxDestLen)<br>Changes the file extension on the given source path and writes the result into a destination buffer. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplExtractFileExtension](#ga6abff4fe3df581473cc20dfa114f0ff0) (const char \*sourcePath)<br>Extracts the file extension from the given source path. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplExtractFileName](#gad7997c86b02b97874fb70dc6e1c2e365) (const char \*sourcePath)<br>Extracts the file name including the file extension from the given source path. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplExtractFilePath](#gaa44f46271d45007708909a0789db78b8) (const char \*sourcePath, char \*destPath, const size_t maxDestLen)<br>Extracts the directory path from the given file path. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplGetExecutableFilePath](#ga10887baaf939a0554a7cfb1572ea0873) (char \*destPath, const size_t maxDestLen)<br>Gets the full path to this executable, including the executable file name. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplGetHomePath](#ga6d5a27cce9dd4aa6c186b6e8774a4eaf) (char \*destPath, const size_t maxDestLen)<br>Gets the full path to your home directory. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplPathCombine](#ga4ee3fdba466fc73d57500b4375ad13ef) (char \*destPath, const size_t maxDestPathLen, const size_t pathCount,...)<br>Combines all given paths by the platform's path separator for a fixed number of arguments. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplPathNormalize](#ga79a8168a87f7997894b7ee8386a486a3) (const char \*sourcePath, char \*destPath, const size_t maxDestLen)<br>Normalizes the specified source path into the dest path and len. |

<a name="details"></a>
## Detailed Description

This category contains functions for retrieving and building paths.

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga4c92567cfcfdfdb913ed00272d0fbdac"></a>
## fplChangeFileExtension()

```c
fpl_common_api size_t fplChangeFileExtension ( const char * filePath, const char * newFileExtension, char * destPath, const size_t maxDestLen )
```

Changes the file extension on the given source path and writes the result into a destination buffer.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | filePath | The file path to search for the extension. |
| \[in\] | newFileExtension | The new file extension. |
| \[out\] | destPath | The destination buffer. |
| \[in\] | maxDestLen | The total number of characters available in the destination buffer. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator.

> **See also:** [Changing the file extension](Working-with-Paths-Files#subsection_category_io_paths_utils_changefileext)

<a name="ga6abff4fe3df581473cc20dfa114f0ff0"></a>
## fplExtractFileExtension()

```c
fpl_common_api const char * fplExtractFileExtension ( const char * sourcePath)
```

Extracts the file extension from the given source path.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | sourcePath | The source path to extract from. |

> **Returns:** Returns the pointer to the first character of the extension.

> **See also:** [Extracting the file extension](Working-with-Paths-Files#subsection_category_io_paths_utils_extractfileext)

<a name="gad7997c86b02b97874fb70dc6e1c2e365"></a>
## fplExtractFileName()

```c
fpl_common_api const char * fplExtractFileName ( const char * sourcePath)
```

Extracts the file name including the file extension from the given source path.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | sourcePath | The source path to extract from. |

> **Returns:** Returns the pointer to the first character of the filename.

> **See also:** [Extracting the file name](Working-with-Paths-Files#subsection_category_io_paths_utils_extractfilename)

<a name="gaa44f46271d45007708909a0789db78b8"></a>
## fplExtractFilePath()

```c
fpl_common_api size_t fplExtractFilePath ( const char * sourcePath, char * destPath, const size_t maxDestLen )
```

Extracts the directory path from the given file path.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | sourcePath | The source path to extract from. |
| \[out\] | destPath | The destination buffer. |
| \[in\] | maxDestLen | The total number of characters available in the destination buffer. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator.

> **Note:** A file name without any directory results in an empty path, a file in the root directory keeps the root separator (e.g. "/" or the drive root on Win32).

> **See also:** [Extracting the file path](Working-with-Paths-Files#subsection_category_io_paths_utils_extractfilepath)

<a name="ga10887baaf939a0554a7cfb1572ea0873"></a>
## fplGetExecutableFilePath()

```c
fpl_platform_api size_t fplGetExecutableFilePath ( char * destPath, const size_t maxDestLen )
```

Gets the full path to this executable, including the executable file name.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | destPath | The destination buffer. |
| \[in\] | maxDestLen | The total number of characters available in the destination buffer. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator.

> **See also:** [Get executable file path](Working-with-Paths-Files#subsection_category_io_paths_get_exepath)

<a name="ga6d5a27cce9dd4aa6c186b6e8774a4eaf"></a>
## fplGetHomePath()

```c
fpl_platform_api size_t fplGetHomePath ( char * destPath, const size_t maxDestLen )
```

Gets the full path to your home directory.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | destPath | The destination buffer. |
| \[in\] | maxDestLen | The total number of characters available in the destination buffer. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator.

> **See also:** [Getting the home directory path](Working-with-Paths-Files#subsection_category_io_paths_get_home)

<a name="ga4ee3fdba466fc73d57500b4375ad13ef"></a>
## fplPathCombine()

```c
fpl_common_api size_t fplPathCombine ( char * destPath, const size_t maxDestPathLen, const size_t pathCount, ... )
```

Combines all given paths by the platform's path separator for a fixed number of arguments.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | destPath | The destination buffer. |
| \[in\] | maxDestPathLen | The total number of characters available in the destination buffer. |
| \[in\] | pathCount | The number of dynamic path arguments. |
| \[in\] | ... | The dynamic path arguments. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator.

> **Note:** Empty or null paths are skipped, so no separator is put in front of the first non-empty path.

> **See also:** [Combining paths](Working-with-Paths-Files#subsection_category_io_paths_utils_pathcombine)

<a name="ga79a8168a87f7997894b7ee8386a486a3"></a>
## fplPathNormalize()

```c
fpl_platform_api size_t fplPathNormalize ( const char * sourcePath, char * destPath, const size_t maxDestLen )
```

Normalizes the specified source path into the dest path and len.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | sourcePath | The source path. |
| \[out\] | destPath | The destination buffer. |
| \[in\] | maxDestLen | The total number of characters available in the destination buffer. |

> **Returns:** Returns the number of required/written characters, excluding the null-terminator.

> **Note:** \[Win32\] The path has no length limit. \[POSIX\] The resolved path is limited to PATH_MAX, like every path the system accepts.
