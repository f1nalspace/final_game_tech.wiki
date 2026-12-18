This category contains types and functions for handling files and directories. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplFileEntry](fplFileEntry-Struct-Reference)<br>A structure containing the information for a file or directory (name, type, attributes, etc.). [More...](fplFileEntry-Struct-Reference#details) |
| struct | [fplFileHandle](fplFileHandle-Struct-Reference)<br>The file handle structure. [More...](fplFileHandle-Struct-Reference#details) |
| union | [fplFilePermissions](fplFilePermissions-Union-Reference)<br>[fplFilePermissionMasks](#ga59c3af14b7a224261a59f25891a51477) operator overloads for C++. [More...](fplFilePermissions-Union-Reference#details) |
| struct | [fplFilePermissions::\[struct\].__unnamed0__](fplFilePermissions-struct-unnamed0-Struct-Reference) |
| struct | [fplFileTimeStamps](fplFileTimeStamps-Struct-Reference)<br>A structure containing timestamps for creation/access/modify date. [More...](fplFileTimeStamps-Struct-Reference#details) |
| union | [fplInternalFileEntryHandle](fplInternalFileEntryHandle-Union-Reference)<br>FileAttributeFlags operator overloads for C++. [More...](fplInternalFileEntryHandle-Union-Reference#details) |
| union | [fplInternalFileHandle](fplInternalFileHandle-Union-Reference)<br>A union containing the internal file handle for any platform. [More...](fplInternalFileHandle-Union-Reference#details) |
| struct | [fplInternalFileRootInfo](fplInternalFileRootInfo-Struct-Reference)<br>A structure containing the internal root file information. [More...](fplInternalFileRootInfo-Struct-Reference#details) |

### <a name="typedef-members"></a> Typedefs

| Type | Name |
|---|---|
| typedef uint64_t | [fplFileTimeStamp](#ga2c22cc224cf3dedcf1518254f4085869)<br>The elapsed seconds since the UNIX epoch (1970-01-01 00:00:00). |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplFileAttributeFlags](#gaa851beac4d192774aa40d8ea6db3a92e) { <br> [fplFileAttributeFlags_None](#ggaa851beac4d192774aa40d8ea6db3a92ea2156c9cc669b383ebca79a461d4d0fab) , [fplFileAttributeFlags_Normal](#ggaa851beac4d192774aa40d8ea6db3a92ea4c2cebfb10d94fd35dad555235ed1294) , [fplFileAttributeFlags_Hidden](#ggaa851beac4d192774aa40d8ea6db3a92ea7552f6d5e72cf99eefff0473b25c400a) , [fplFileAttributeFlags_System](#ggaa851beac4d192774aa40d8ea6db3a92ea608fbbba2833b74f3553f322ac5a2905) , <br> [fplFileAttributeFlags_Archive](#ggaa851beac4d192774aa40d8ea6db3a92ea059419688984e6bfadefba5d4f53ff3d) <br> }<br>An enumeration of file attribute flags (Normal, Readonly, Hidden, etc.). [More...](#gaa851beac4d192774aa40d8ea6db3a92e) |
| enum | [fplFileEntryType](#gadba9ac7fcf14797bdcd438f4258c986e) { [fplFileEntryType_Unknown](#ggadba9ac7fcf14797bdcd438f4258c986ea4fced6b4f32ba5c320af89796c8dbf8a) , [fplFileEntryType_File](#ggadba9ac7fcf14797bdcd438f4258c986eacc53c7120509f26fbafe54bd12825968) , [fplFileEntryType_Directory](#ggadba9ac7fcf14797bdcd438f4258c986ea9047947bb5eaae3ccf7663878b930ebb) }<br>An enumeration of file entry types (File, Directory, etc.). [More...](#gadba9ac7fcf14797bdcd438f4258c986e) |
| enum | [fplFilePermissionFlags](#gab0e1ad7e10fad20964972918791f61d5) { [fplFilePermissionFlags_All](#ggab0e1ad7e10fad20964972918791f61d5aff0ab6cc0c0a9863f8908fe9224301e7) , [fplFilePermissionFlags_CanExecuteSearch](#ggab0e1ad7e10fad20964972918791f61d5a9ff6024916563b9096aec7d702ad20d8) , [fplFilePermissionFlags_CanWrite](#ggab0e1ad7e10fad20964972918791f61d5aed6d53d8dc2cd574c224cdc54a52c479) , [fplFilePermissionFlags_CanRead](#ggab0e1ad7e10fad20964972918791f61d5aa37a00850b87388691dc8a4dd564aa59) }<br>An enumeration of file permission flags. [More...](#gab0e1ad7e10fad20964972918791f61d5) |
| enum | [fplFilePermissionMasks](#ga59c3af14b7a224261a59f25891a51477) { [fplFilePermissionMasks_None](#gga59c3af14b7a224261a59f25891a51477acb57f52ff1c753648bf7905e2a402813) , [fplFilePermissionMasks_User](#gga59c3af14b7a224261a59f25891a51477ab864f64fbada4a0a144c641f56b23471) , [fplFilePermissionMasks_Group](#gga59c3af14b7a224261a59f25891a51477a1c4d631f5ee44104ff06947bc841a28d) , [fplFilePermissionMasks_Owner](#gga59c3af14b7a224261a59f25891a51477ac5f2725eb282a23b07c1d39c5b587baf) }<br>[fplFilePermissionFlags](#gab0e1ad7e10fad20964972918791f61d5) operator overloads for C++. [More...](#ga59c3af14b7a224261a59f25891a51477) |
| enum | [fplFilePositionMode](#gaffc7367fb6f1ea607b74c6fc0c861eb6) { [fplFilePositionMode_Beginning](#ggaffc7367fb6f1ea607b74c6fc0c861eb6a57f76c89eca553f49632e02e9c2d0aa1) , [fplFilePositionMode_Current](#ggaffc7367fb6f1ea607b74c6fc0c861eb6a76d91875c3aaa86e97299e13043395a7) , [fplFilePositionMode_End](#ggaffc7367fb6f1ea607b74c6fc0c861eb6acbec8100328ecdd21dc4c6cd8caa10f5) }<br>An enumeration of file position modes (Beginning, Current, End). [More...](#gaffc7367fb6f1ea607b74c6fc0c861eb6) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplDirectoriesCreate](#gac828015bd5e6c5b856f9972416d81c8d) (const char \*path)<br>Creates all the directories in the given path. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplDirectoryExists](#ga1a499efec1480c30a0eb024b15e7aa7b) (const char \*path)<br>Checks if the given directory exists and returns a boolean indicating its existence. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplDirectoryListBegin](#ga4eb368550666c16ec6bc665b8143603d) (const char \*path, const char \*filter, [fplFileEntry](fplFileEntry-Struct-Reference) \*entry)<br>Iterates through files/directories in the given directory. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplDirectoryListEnd](#ga5d8bcd1e777230492f29351a16b3f64e) ([fplFileEntry](fplFileEntry-Struct-Reference) \*entry)<br>Releases opened resources from iterating through files/directories. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplDirectoryListNext](#ga279930bf3d4d549f6748304fde4e8c18) ([fplFileEntry](fplFileEntry-Struct-Reference) \*entry)<br>Gets the next file entry from iterating through files/directories. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplDirectoryRemove](#ga0f7c61208a4765b3a459b39f56f664ed) (const char \*path)<br>Deletes the given empty directory without confirmation and returns true when the deletion was successful. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplFileAppendBinary](#ga3d41754ea4a06a190cf086c8fc33028c) (const char \*filePath, [fplFileHandle](fplFileHandle-Struct-Reference) \*outHandle)<br>Creates or appends a binary file by the given string path and returns the handle of it. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) void | [fplFileClose](#gadda084f96c9b7db06950836445d3364b) ([fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle)<br>Closes the given file and releases the underlying resources and clears the handle to zero. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplFileCopy](#gae68e3036525e3b3bb0a62cdb9aa17626) (const char \*sourceFilePath, const char \*targetFilePath, const bool overwrite)<br>Copies the given source file to the target path and returns true when the copy was successful. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplFileCreateBinary](#ga2f68ddfa5929509f421b5dd37487c470) (const char \*filePath, [fplFileHandle](fplFileHandle-Struct-Reference) \*outHandle)<br>Creates a binary file for writing to the given string path and returns the handle of it. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplFileDelete](#gad9c42b4dedb357fd0297651a0f138571) (const char \*filePath)<br>Deletes the given file without confirmation and returns true when the deletion was successful. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplFileExists](#ga59e62f89ae79388b8da03069b1dcb7da) (const char \*filePath)<br>Checks if the file exists and returns a boolean indicating the existence. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplFileFlush](#ga1544d374ce403025ffea648cba84a589) ([fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle)<br>Flushes the buffers of the given file and causes all buffered data to be written to a file. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplFileGetPosition](#gaf19f4cda829907b0f610d99e23ee0afc) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle)<br>Gets the current file position in bytes. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint32_t | [fplFileGetPosition32](#ga65fd9fc0617fd3eaac962641ee03548a) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle)<br>Gets the current file position in bytes. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplFileGetPosition64](#ga5def8b9557f60dbb0e2cce61a6b8203c) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle)<br>Gets the current file position in bytes. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplFileGetSizeFromHandle](#ga872b7bc85a5ce4b1a36cd7db8d966b62) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle)<br>Gets the file size in bytes for an opened file. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint32_t | [fplFileGetSizeFromHandle32](#ga293b749c7ab96c423b2bb234eabfd522) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle)<br>Gets the file size in bytes for an opened file. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplFileGetSizeFromHandle64](#gaaed70e1a0dd12f81ac6734edbbf329ae) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle)<br>Gets the file size in bytes for an opened file. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplFileGetSizeFromPath](#ga6a1e3c734bad62def8c467aef9e27e8b) (const char \*filePath)<br>Gets the file size in bytes for the given file. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint32_t | [fplFileGetSizeFromPath32](#ga56f17c3e25969305c2cd4bd75e13cd9b) (const char \*filePath)<br>Gets the file size in bytes for the given file. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplFileGetSizeFromPath64](#ga196d9f936fcb07a19098526c07d2a8e2) (const char \*filePath)<br>Gets the file size in bytes for the given file. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplFileGetTimestampsFromHandle](#gac218af5d5c636ca714372a76dfd95910) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle, [fplFileTimeStamps](fplFileTimeStamps-Struct-Reference) \*outStamps)<br>Gets the timestamps for an opened file. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplFileGetTimestampsFromPath](#ga9b1522dbe0e7a500fa75cffb57726bb6) (const char \*filePath, [fplFileTimeStamps](fplFileTimeStamps-Struct-Reference) \*outStamps)<br>Gets the timestamps for the given file. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplFileMove](#ga24cd3d225ea766df7bd2008c4dfae51f) (const char \*sourceFilePath, const char \*targetFilePath)<br>Moves the given source file to the target file and returns true when the move was successful. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplFileOpenBinary](#gafe43b6d33b37fdd1a8f84b2a7b16348f) (const char \*filePath, [fplFileHandle](fplFileHandle-Struct-Reference) \*outHandle)<br>Opens a binary file for reading from a string path and returns the handle of it. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplFileReadBlock](#gaa0a0a93a64140c8dd023cfd433bf215c) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle, const size_t sizeToRead, void \*targetBuffer, const size_t maxTargetBufferSize)<br>Reads a block from the given file and returns the number of bytes read. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint32_t | [fplFileReadBlock32](#gadccad97ea92e1ba41e43cea415c31146) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle, const uint32_t sizeToRead, void \*targetBuffer, const uint32_t maxTargetBufferSize)<br>Reads a block from the given file and returns the number of bytes read. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplFileReadBlock64](#gaff757450ef10b51cd52965170e22d788) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle, const uint64_t sizeToRead, void \*targetBuffer, const uint64_t maxTargetBufferSize)<br>Reads a block from the given file and returns the number of bytes read. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplFileSetPosition](#gadbb570098b9dd3669e3293cfd29e8221) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle, const intptr_t position, const [fplFilePositionMode](#gaffc7367fb6f1ea607b74c6fc0c861eb6) mode)<br>Sets the current file position by the given position, depending on the mode it's absolute or relative. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint32_t | [fplFileSetPosition32](#gaf79196599cf7a1fa10f176d3db035391) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle, const int32_t position, const [fplFilePositionMode](#gaffc7367fb6f1ea607b74c6fc0c861eb6) mode)<br>Sets the current file position by the given position, depending on the mode it's absolute or relative. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplFileSetPosition64](#gad589cc804789f1a38632d675f4c56a00) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle, const int64_t position, const [fplFilePositionMode](#gaffc7367fb6f1ea607b74c6fc0c861eb6) mode)<br>Sets the current file position by the given position, depending on the mode it's absolute or relative. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplFileTryGetSizeFromHandle](#ga4524be29851792ac0ef320daceea3a04) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle, uint64_t \*outSize)<br>Tries to get the full 64-bit file size in bytes for an opened file, distinguishing a zero-byte file from an error. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplFileTryGetSizeFromPath](#ga1be6a04e77ad5a7950ca43a86f777793) (const char \*filePath, uint64_t \*outSize)<br>Tries to get the full 64-bit file size in bytes for the given file, distinguishing a zero-byte file from an error. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) size_t | [fplFileWriteBlock](#gabc864fd588e0095dd71d97b0348f7d79) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle, const void \*sourceBuffer, const size_t sourceSize)<br>Writes a block to the given file and returns the number of written bytes. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint32_t | [fplFileWriteBlock32](#ga9026feddee0a08ee8638ce68b9ba0eff) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle, const void \*sourceBuffer, const uint32_t sourceSize)<br>Writes a block to the given file and returns the number of written bytes. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) uint64_t | [fplFileWriteBlock64](#ga905271a170d6b466bd5b291f127656ee) (const [fplFileHandle](fplFileHandle-Struct-Reference) \*fileHandle, const void \*sourceBuffer, const uint64_t sourceSize)<br>Writes a block to the given file and returns the number of written bytes. |

<a name="details"></a>
## Detailed Description

This category contains types and functions for handling files and directories.

<a name="doc-typedef-members"></a>
## Typedef Documentation

<a name="ga2c22cc224cf3dedcf1518254f4085869"></a>
## fplFileTimeStamp

```c
typedef uint64_t fplFileTimeStamp
```

The elapsed seconds since the UNIX epoch (1970-01-01 00:00:00).

Definition at line [9362](final-platform-layer-h#l09362) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="gaa851beac4d192774aa40d8ea6db3a92e"></a>
## fplFileAttributeFlags

```c
enum fplFileAttributeFlags
```

An enumeration of file attribute flags (Normal, Readonly, Hidden, etc.).

| Name | Description |
|---|---|
| <a name="ggaa851beac4d192774aa40d8ea6db3a92ea2156c9cc669b383ebca79a461d4d0fab"></a>fplFileAttributeFlags_None | No attributes. |
| <a name="ggaa851beac4d192774aa40d8ea6db3a92ea4c2cebfb10d94fd35dad555235ed1294"></a>fplFileAttributeFlags_Normal | Normal. |
| <a name="ggaa851beac4d192774aa40d8ea6db3a92ea7552f6d5e72cf99eefff0473b25c400a"></a>fplFileAttributeFlags_Hidden | Hidden. |
| <a name="ggaa851beac4d192774aa40d8ea6db3a92ea608fbbba2833b74f3553f322ac5a2905"></a>fplFileAttributeFlags_System | System. |
| <a name="ggaa851beac4d192774aa40d8ea6db3a92ea059419688984e6bfadefba5d4f53ff3d"></a>fplFileAttributeFlags_Archive | Archive. |

Definition at line [9321](final-platform-layer-h#l09321) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gadba9ac7fcf14797bdcd438f4258c986e"></a>
## fplFileEntryType

```c
enum fplFileEntryType
```

An enumeration of file entry types (File, Directory, etc.).

| Name | Description |
|---|---|
| <a name="ggadba9ac7fcf14797bdcd438f4258c986ea4fced6b4f32ba5c320af89796c8dbf8a"></a>fplFileEntryType_Unknown | Unknown entry type. |
| <a name="ggadba9ac7fcf14797bdcd438f4258c986eacc53c7120509f26fbafe54bd12825968"></a>fplFileEntryType_File | Entry is a file. |
| <a name="ggadba9ac7fcf14797bdcd438f4258c986ea9047947bb5eaae3ccf7663878b930ebb"></a>fplFileEntryType_Directory | Entry is a directory. |

Definition at line [9255](final-platform-layer-h#l09255) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gab0e1ad7e10fad20964972918791f61d5"></a>
## fplFilePermissionFlags

```c
enum fplFilePermissionFlags
```

An enumeration of file permission flags.

| Name | Description |
|---|---|
| <a name="ggab0e1ad7e10fad20964972918791f61d5aff0ab6cc0c0a9863f8908fe9224301e7"></a>fplFilePermissionFlags_All | All (Read, Write, Execute, Search). |
| <a name="ggab0e1ad7e10fad20964972918791f61d5a9ff6024916563b9096aec7d702ad20d8"></a>fplFilePermissionFlags_CanExecuteSearch | CanExecute. |
| <a name="ggab0e1ad7e10fad20964972918791f61d5aed6d53d8dc2cd574c224cdc54a52c479"></a>fplFilePermissionFlags_CanWrite | CanWrite. |
| <a name="ggab0e1ad7e10fad20964972918791f61d5aa37a00850b87388691dc8a4dd564aa59"></a>fplFilePermissionFlags_CanRead | CanRead. |

Definition at line [9268](final-platform-layer-h#l09268) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga59c3af14b7a224261a59f25891a51477"></a>
## fplFilePermissionMasks

```c
enum fplFilePermissionMasks
```

[fplFilePermissionFlags](#gab0e1ad7e10fad20964972918791f61d5) operator overloads for C++.

An enumeration of file permission types.

| Name | Description |
|---|---|
| <a name="gga59c3af14b7a224261a59f25891a51477acb57f52ff1c753648bf7905e2a402813"></a>fplFilePermissionMasks_None | No mask. |
| <a name="gga59c3af14b7a224261a59f25891a51477ab864f64fbada4a0a144c641f56b23471"></a>fplFilePermissionMasks_User | User. |
| <a name="gga59c3af14b7a224261a59f25891a51477a1c4d631f5ee44104ff06947bc841a28d"></a>fplFilePermissionMasks_Group | Group. |
| <a name="gga59c3af14b7a224261a59f25891a51477ac5f2725eb282a23b07c1d39c5b587baf"></a>fplFilePermissionMasks_Owner | Owner. |

Definition at line [9285](final-platform-layer-h#l09285) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaffc7367fb6f1ea607b74c6fc0c861eb6"></a>
## fplFilePositionMode

```c
enum fplFilePositionMode
```

An enumeration of file position modes (Beginning, Current, End).

| Name | Description |
|---|---|
| <a name="ggaffc7367fb6f1ea607b74c6fc0c861eb6a57f76c89eca553f49632e02e9c2d0aa1"></a>fplFilePositionMode_Beginning | Starts from the beginning. |
| <a name="ggaffc7367fb6f1ea607b74c6fc0c861eb6a76d91875c3aaa86e97299e13043395a7"></a>fplFilePositionMode_Current | Starts from the current position. |
| <a name="ggaffc7367fb6f1ea607b74c6fc0c861eb6acbec8100328ecdd21dc4c6cd8caa10f5"></a>fplFilePositionMode_End | Starts from the end. |

Definition at line [9242](final-platform-layer-h#l09242) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="gac828015bd5e6c5b856f9972416d81c8d"></a>
## fplDirectoriesCreate()

```c
fpl_platform_api bool fplDirectoriesCreate ( const char * path)
```

Creates all the directories in the given path.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | path | The path to the directory. |

> **Returns:** Returns true when the last directory was created or already exists, false otherwise.

<a name="ga1a499efec1480c30a0eb024b15e7aa7b"></a>
## fplDirectoryExists()

```c
fpl_platform_api bool fplDirectoryExists ( const char * path)
```

Checks if the given directory exists and returns a boolean indicating its existence.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | path | The path to the directory. |

> **Returns:** Returns true when the directory exists, false otherwise.

<a name="ga4eb368550666c16ec6bc665b8143603d"></a>
## fplDirectoryListBegin()

```c
fpl_platform_api bool fplDirectoryListBegin ( const char * path, const char * filter, fplFileEntry * entry )
```

Iterates through files/directories in the given directory.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | path | The full path. An empty path is the current working directory. |
| \[in\] | filter | The filter wildcard. If empty or null, it is rewritten internally to "\*" (match all) and stored as such in the entry's internal root info. |
| \[out\] | entry | Reference to the file entry structure [fplFileEntry](fplFileEntry-Struct-Reference). |

> **Returns:** Returns true when there was a first entry found, false otherwise.

> **Note:** This function is not recursive, so it will traverse the first level only!

When no initial entry is found, the resources are automatically cleaned up.

path
> and
> 
> filter
> are copied into fixed-size buffers inside
> 
> entry
> ; the caller may free or reuse the source strings immediately after this call returns.

The entries "." and ".." are never returned.

> **See also:** [Directory Traversing](Working-with-Paths-Files#section_category_io_paths_traversing)

<a name="ga5d8bcd1e777230492f29351a16b3f64e"></a>
## fplDirectoryListEnd()

```c
fpl_platform_api void fplDirectoryListEnd ( fplFileEntry * entry)
```

Releases opened resources from iterating through files/directories.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | entry | Reference to the file entry structure [fplFileEntry](fplFileEntry-Struct-Reference). |

> **Note:** It's safe to call this when the file entry is already closed.

> **See also:** [Directory Traversing](Working-with-Paths-Files#section_category_io_paths_traversing)

<a name="ga279930bf3d4d549f6748304fde4e8c18"></a>
## fplDirectoryListNext()

```c
fpl_platform_api bool fplDirectoryListNext ( fplFileEntry * entry)
```

Gets the next file entry from iterating through files/directories.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | entry | Reference to the file entry structure [fplFileEntry](fplFileEntry-Struct-Reference). |

> **Returns:** Returns true when there was a next file, otherwise false if not.

> **Note:** This function is not recursive, so it will traverse the first level only!

When no entries are found, the resources are automatically cleaned up.

The entries "." and ".." are never returned.

> **See also:** [Directory Traversing](Working-with-Paths-Files#section_category_io_paths_traversing)

<a name="ga0f7c61208a4765b3a459b39f56f664ed"></a>
## fplDirectoryRemove()

```c
fpl_platform_api bool fplDirectoryRemove ( const char * path)
```

Deletes the given empty directory without confirmation and returns true when the deletion was successful.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | path | The path to the directory. |

> **Returns:** Returns true when the empty directory was deleted, false otherwise.

<a name="ga3d41754ea4a06a190cf086c8fc33028c"></a>
## fplFileAppendBinary()

```c
fpl_platform_api bool fplFileAppendBinary ( const char * filePath, fplFileHandle * outHandle )
```

Creates or appends a binary file by the given string path and returns the handle of it.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | filePath | The file path. |
| \[out\] | outHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |

> **Returns:** Returns true when the binary file was created / open for appending, false otherwise.

> **See also:** [Creating a Binary File](Using-Binary-Files#subsection_category_io_binaryfiles_write_create)

<a name="gadda084f96c9b7db06950836445d3364b"></a>
## fplFileClose()

```c
fpl_platform_api void fplFileClose ( fplFileHandle * fileHandle)
```

Closes the given file and releases the underlying resources and clears the handle to zero.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |

> **See also:** [Opening a Binary File](Using-Binary-Files#subsection_category_io_binaryfiles_read_open)

<a name="gae68e3036525e3b3bb0a62cdb9aa17626"></a>
## fplFileCopy()

```c
fpl_platform_api bool fplFileCopy ( const char * sourceFilePath, const char * targetFilePath, const bool overwrite )
```

Copies the given source file to the target path and returns true when the copy was successful.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | sourceFilePath | The source file path. |
| \[in\] | targetFilePath | The target file path. |
| \[in\] | overwrite | The overwrite boolean indicating if the file can be overwritten or not. When false, the call fails when the target exists and the target is left untouched. |

> **Returns:** Returns true when the file was copied, false otherwise.

> **Note:** On POSIX a target that the call created is removed again when the copy fails, a new target gets the permission bits of the source minus umask and an overwritten target keeps its own.

<a name="ga2f68ddfa5929509f421b5dd37487c470"></a>
## fplFileCreateBinary()

```c
fpl_platform_api bool fplFileCreateBinary ( const char * filePath, fplFileHandle * outHandle )
```

Creates a binary file for writing to the given string path and returns the handle of it.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | filePath | The file path. |
| \[out\] | outHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |

> **Returns:** Returns true when the binary file was created, false otherwise.

> **See also:** [Creating a Binary File](Using-Binary-Files#subsection_category_io_binaryfiles_write_create)

<a name="gad9c42b4dedb357fd0297651a0f138571"></a>
## fplFileDelete()

```c
fpl_platform_api bool fplFileDelete ( const char * filePath)
```

Deletes the given file without confirmation and returns true when the deletion was successful.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | filePath | The path to the file. |

> **Returns:** Returns true when the file was deleted, false otherwise.

<a name="ga59e62f89ae79388b8da03069b1dcb7da"></a>
## fplFileExists()

```c
fpl_platform_api bool fplFileExists ( const char * filePath)
```

Checks if the file exists and returns a boolean indicating the existence.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | filePath | The path to the file. |

> **Returns:** Returns true when the file exists, false otherwise.

<a name="ga1544d374ce403025ffea648cba84a589"></a>
## fplFileFlush()

```c
fpl_platform_api bool fplFileFlush ( fplFileHandle * fileHandle)
```

Flushes the buffers of the given file and causes all buffered data to be written to a file.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |

> **Returns:** Returns true when the file buffer was flushed, false otherwise.

<a name="gaf19f4cda829907b0f610d99e23ee0afc"></a>
## fplFileGetPosition()

```c
fpl_common_api size_t fplFileGetPosition ( const fplFileHandle * fileHandle)
```

Gets the current file position in bytes.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |

> **Returns:** Returns the current file position in bytes.

> **Note:** Depending on the platform/architecture, this supports a max size of 2^31 or 2^63 bytes.

> **See also:** [Getting the current file position](Using-Binary-Files#subsection_category_io_binaryfiles_pos_get)

<a name="ga65fd9fc0617fd3eaac962641ee03548a"></a>
## fplFileGetPosition32()

```c
fpl_platform_api uint32_t fplFileGetPosition32 ( const fplFileHandle * fileHandle)
```

Gets the current file position in bytes.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |

> **Returns:** Returns the current file position in bytes.

> **Note:** Supports max size of 2^31.

> **See also:** [Getting the current file position](Using-Binary-Files#subsection_category_io_binaryfiles_pos_get)

<a name="ga5def8b9557f60dbb0e2cce61a6b8203c"></a>
## fplFileGetPosition64()

```c
fpl_platform_api uint64_t fplFileGetPosition64 ( const fplFileHandle * fileHandle)
```

Gets the current file position in bytes.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |

> **Returns:** Returns the current file position in bytes.

> **Note:** Supports max size of 2^63.

> **See also:** [Getting the current file position](Using-Binary-Files#subsection_category_io_binaryfiles_pos_get)

<a name="ga872b7bc85a5ce4b1a36cd7db8d966b62"></a>
## fplFileGetSizeFromHandle()

```c
fpl_common_api size_t fplFileGetSizeFromHandle ( const fplFileHandle * fileHandle)
```

Gets the file size in bytes for an opened file.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |

> **Returns:** Returns the file size in bytes or zero.

> **Note:** Depending on the platform/architecture, this supports a max size of 2^31 or 2^63 bytes.

<a name="ga293b749c7ab96c423b2bb234eabfd522"></a>
## fplFileGetSizeFromHandle32()

```c
fpl_platform_api uint32_t fplFileGetSizeFromHandle32 ( const fplFileHandle * fileHandle)
```

Gets the file size in bytes for an opened file.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |

> **Returns:** Returns the file size in bytes or zero.

> **Note:** Supports max size of 2^31.

<a name="gaaed70e1a0dd12f81ac6734edbbf329ae"></a>
## fplFileGetSizeFromHandle64()

```c
fpl_platform_api uint64_t fplFileGetSizeFromHandle64 ( const fplFileHandle * fileHandle)
```

Gets the file size in bytes for an opened file.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |

> **Returns:** Returns the file size in bytes or zero.

> **Note:** Supports max size of 2^63.

<a name="ga6a1e3c734bad62def8c467aef9e27e8b"></a>
## fplFileGetSizeFromPath()

```c
fpl_platform_api size_t fplFileGetSizeFromPath ( const char * filePath)
```

Gets the file size in bytes for the given file.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | filePath | The path to the file. |

> **Returns:** Returns the file size in bytes or zero.

> **Note:** Depending on the platform/architecture, this supports a max size of 2^31 or 2^63 bytes.

<a name="ga56f17c3e25969305c2cd4bd75e13cd9b"></a>
## fplFileGetSizeFromPath32()

```c
fpl_platform_api uint32_t fplFileGetSizeFromPath32 ( const char * filePath)
```

Gets the file size in bytes for the given file.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | filePath | The path to the file. |

> **Returns:** Returns the file size in bytes or zero.

> **Note:** Supports max size of 2^31.

<a name="ga196d9f936fcb07a19098526c07d2a8e2"></a>
## fplFileGetSizeFromPath64()

```c
fpl_platform_api uint64_t fplFileGetSizeFromPath64 ( const char * filePath)
```

Gets the file size in bytes for the given file.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | filePath | The path to the file. |

> **Returns:** Returns the file size in bytes or zero.

> **Note:** Supports max size of 2^63.

<a name="gac218af5d5c636ca714372a76dfd95910"></a>
## fplFileGetTimestampsFromHandle()

```c
fpl_platform_api bool fplFileGetTimestampsFromHandle ( const fplFileHandle * fileHandle, fplFileTimeStamps * outStamps )
```

Gets the timestamps for an opened file.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |
| \[out\] | outStamps | Reference to the file timestamps structure [fplFileTimeStamps](fplFileTimeStamps-Struct-Reference). |

> **Returns:** Returns true when the function succeeded, false otherwise.

<a name="ga9b1522dbe0e7a500fa75cffb57726bb6"></a>
## fplFileGetTimestampsFromPath()

```c
fpl_platform_api bool fplFileGetTimestampsFromPath ( const char * filePath, fplFileTimeStamps * outStamps )
```

Gets the timestamps for the given file.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | filePath | The path to the file. |
| \[out\] | outStamps | Reference to the file timestamps structure [fplFileTimeStamps](fplFileTimeStamps-Struct-Reference). |

> **Returns:** Returns true when the function succeeded, false otherwise.

<a name="ga24cd3d225ea766df7bd2008c4dfae51f"></a>
## fplFileMove()

```c
fpl_platform_api bool fplFileMove ( const char * sourceFilePath, const char * targetFilePath )
```

Moves the given source file to the target file and returns true when the move was successful.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | sourceFilePath | The source file path. |
| \[in\] | targetFilePath | The target file path. |

> **Returns:** Returns true when the file was moved, false otherwise.

<a name="gafe43b6d33b37fdd1a8f84b2a7b16348f"></a>
## fplFileOpenBinary()

```c
fpl_platform_api bool fplFileOpenBinary ( const char * filePath, fplFileHandle * outHandle )
```

Opens a binary file for reading from a string path and returns the handle of it.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | filePath | The file path. |
| \[out\] | outHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |

> **Returns:** Returns true when the binary file was opened, false otherwise.

> **See also:** [Opening a Binary File](Using-Binary-Files#subsection_category_io_binaryfiles_read_open)

<a name="gaa0a0a93a64140c8dd023cfd433bf215c"></a>
## fplFileReadBlock()

```c
fpl_platform_api size_t fplFileReadBlock ( const fplFileHandle * fileHandle, const size_t sizeToRead, void * targetBuffer, const size_t maxTargetBufferSize )
```

Reads a block from the given file and returns the number of bytes read.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |
| \[in\] | sizeToRead | The number of bytes to read. |
| \[out\] | targetBuffer | The target memory to write into. |
| \[in\] | maxTargetBufferSize | Total number of bytes available in the target buffer. |

> **Returns:** Returns the number of bytes read, or 0 on EOF or hard error.

> **Note:** A return of 0 is ambiguous: it may mean end-of-file or a read failure (NULL handle, invalid handle, OS-level read error). Disambiguate via the matching
> 
> [fplFileGetPosition](#gaf19f4cda829907b0f610d99e23ee0afc)
> /
> 
> [fplFileGetSizeFromHandle](#ga872b7bc85a5ce4b1a36cd7db8d966b62)
> variant, or check
> 
> [fplGetLastError](Error-Handling#gab38a001e602177b8463df215bff5e779)
> .

Depending on the platform/architecture, this supports a max size of 2^31 or 2^63 bytes.

> **See also:** [Reading from the file](Using-Binary-Files#subsection_category_io_binaryfiles_read_readblock)

<a name="gadccad97ea92e1ba41e43cea415c31146"></a>
## fplFileReadBlock32()

```c
fpl_platform_api uint32_t fplFileReadBlock32 ( const fplFileHandle * fileHandle, const uint32_t sizeToRead, void * targetBuffer, const uint32_t maxTargetBufferSize )
```

Reads a block from the given file and returns the number of bytes read.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |
| \[in\] | sizeToRead | The number of bytes to read. |
| \[out\] | targetBuffer | The target memory to write into. |
| \[in\] | maxTargetBufferSize | Total number of bytes available in the target buffer. |

> **Returns:** Returns the number of bytes read, or 0 on EOF or hard error.

> **Note:** A return of 0 is ambiguous: it may mean end-of-file or a read failure (NULL handle, invalid handle, OS-level read error). Disambiguate via
> 
> [fplFileGetPosition32](#ga65fd9fc0617fd3eaac962641ee03548a)
> /
> 
> [fplFileGetSizeFromHandle32](#ga293b749c7ab96c423b2bb234eabfd522)
> , or check
> 
> [fplGetLastError](Error-Handling#gab38a001e602177b8463df215bff5e779)
> .

Supports max size of 2^31.

> **See also:** [Reading from the file](Using-Binary-Files#subsection_category_io_binaryfiles_read_readblock)

<a name="gaff757450ef10b51cd52965170e22d788"></a>
## fplFileReadBlock64()

```c
fpl_platform_api uint64_t fplFileReadBlock64 ( const fplFileHandle * fileHandle, const uint64_t sizeToRead, void * targetBuffer, const uint64_t maxTargetBufferSize )
```

Reads a block from the given file and returns the number of bytes read.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |
| \[in\] | sizeToRead | The number of bytes to read. |
| \[out\] | targetBuffer | The target memory to write into. |
| \[in\] | maxTargetBufferSize | Total number of bytes available in the target buffer. |

> **Returns:** Returns the number of bytes read, or 0 on EOF or hard error.

> **Note:** A return of 0 is ambiguous: it may mean end-of-file or a read failure (NULL handle, invalid handle, OS-level read error). Disambiguate via
> 
> [fplFileGetPosition64](#ga5def8b9557f60dbb0e2cce61a6b8203c)
> /
> 
> [fplFileGetSizeFromHandle64](#gaaed70e1a0dd12f81ac6734edbbf329ae)
> , or check
> 
> [fplGetLastError](Error-Handling#gab38a001e602177b8463df215bff5e779)
> .

Supports max size of 2^63.

> **See also:** [Reading from the file](Using-Binary-Files#subsection_category_io_binaryfiles_read_readblock)

<a name="gadbb570098b9dd3669e3293cfd29e8221"></a>
## fplFileSetPosition()

```c
fpl_common_api size_t fplFileSetPosition ( const fplFileHandle * fileHandle, const intptr_t position, const fplFilePositionMode mode )
```

Sets the current file position by the given position, depending on the mode it's absolute or relative.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |
| \[in\] | position | Position in bytes. |
| \[in\] | mode | Position mode. |

> **Returns:** Returns the new file position in bytes from the beginning of the file, or zero when the file handle is fpl_null or not valid.

> **Note:** When the seek itself fails, Win32 returns zero and POSIX returns the -1 of lseek() converted to the unsigned return type.

Depending on the platform/architecture, this supports a max size of 2^31 or 2^63 bytes.

> **See also:** [Setting the current file position (Seeking)](Using-Binary-Files#subsection_category_io_binaryfiles_pos_set)

<a name="gaf79196599cf7a1fa10f176d3db035391"></a>
## fplFileSetPosition32()

```c
fpl_platform_api uint32_t fplFileSetPosition32 ( const fplFileHandle * fileHandle, const int32_t position, const fplFilePositionMode mode )
```

Sets the current file position by the given position, depending on the mode it's absolute or relative.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |
| \[in\] | position | Position in bytes. |
| \[in\] | mode | Position mode. |

> **Returns:** Returns the new file position in bytes from the beginning of the file, or zero when the file handle is fpl_null or not valid.

> **Note:** When the seek itself fails, Win32 returns zero and POSIX returns the -1 of lseek() converted to the unsigned return type.

Supports max size of 2^31.

> **See also:** [Setting the current file position (Seeking)](Using-Binary-Files#subsection_category_io_binaryfiles_pos_set)

<a name="gad589cc804789f1a38632d675f4c56a00"></a>
## fplFileSetPosition64()

```c
fpl_platform_api uint64_t fplFileSetPosition64 ( const fplFileHandle * fileHandle, const int64_t position, const fplFilePositionMode mode )
```

Sets the current file position by the given position, depending on the mode it's absolute or relative.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |
| \[in\] | position | Position in bytes. |
| \[in\] | mode | Position mode. |

> **Returns:** Returns the new file position in bytes from the beginning of the file, or zero when the file handle is fpl_null or not valid.

> **Note:** When the seek itself fails, Win32 returns zero and POSIX returns the -1 of lseek() converted to the unsigned return type.

Supports max size of 2^63.

> **See also:** [Setting the current file position (Seeking)](Using-Binary-Files#subsection_category_io_binaryfiles_pos_set)

<a name="ga4524be29851792ac0ef320daceea3a04"></a>
## fplFileTryGetSizeFromHandle()

```c
fpl_platform_api bool fplFileTryGetSizeFromHandle ( const fplFileHandle * fileHandle, uint64_t * outSize )
```

Tries to get the full 64-bit file size in bytes for an opened file, distinguishing a zero-byte file from an error.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |
| \[out\] | outSize | Reference that receives the file size in bytes on success. Untouched on failure. |

> **Returns:** Returns true when the size was retrieved, false on any error (NULL input, invalid handle, query failed).

<a name="ga1be6a04e77ad5a7950ca43a86f777793"></a>
## fplFileTryGetSizeFromPath()

```c
fpl_platform_api bool fplFileTryGetSizeFromPath ( const char * filePath, uint64_t * outSize )
```

Tries to get the full 64-bit file size in bytes for the given file, distinguishing a zero-byte file from an error.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | filePath | The path to the file. |
| \[out\] | outSize | Reference that receives the file size in bytes on success. Untouched on failure. |

> **Returns:** Returns true when the size was retrieved, false on any error (NULL input, file not accessible, query failed).

<a name="gabc864fd588e0095dd71d97b0348f7d79"></a>
## fplFileWriteBlock()

```c
fpl_common_api size_t fplFileWriteBlock ( const fplFileHandle * fileHandle, const void * sourceBuffer, const size_t sourceSize )
```

Writes a block to the given file and returns the number of written bytes.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |
| \[in\] | sourceBuffer | Source memory to read from. |
| \[in\] | sourceSize | Number of bytes to write. |

> **Returns:** Returns the number of bytes written or zero.

> **Note:** Depending on the platform/architecture, this supports a max size of 2^31 or 2^63 bytes.

> **See also:** [Writing to the file](Using-Binary-Files#subsection_category_io_binaryfiles_write_writeblock)

<a name="ga9026feddee0a08ee8638ce68b9ba0eff"></a>
## fplFileWriteBlock32()

```c
fpl_platform_api uint32_t fplFileWriteBlock32 ( const fplFileHandle * fileHandle, const void * sourceBuffer, const uint32_t sourceSize )
```

Writes a block to the given file and returns the number of written bytes.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |
| \[in\] | sourceBuffer | Source memory to read from. |
| \[in\] | sourceSize | Number of bytes to write. |

> **Returns:** Returns the number of bytes written or zero.

> **Note:** Supports max size of 2^31.

> **See also:** [Writing to the file](Using-Binary-Files#subsection_category_io_binaryfiles_write_writeblock)

<a name="ga905271a170d6b466bd5b291f127656ee"></a>
## fplFileWriteBlock64()

```c
fpl_platform_api uint64_t fplFileWriteBlock64 ( const fplFileHandle * fileHandle, const void * sourceBuffer, const uint64_t sourceSize )
```

Writes a block to the given file and returns the number of written bytes.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | fileHandle | Reference to the file handle structure [fplFileHandle](fplFileHandle-Struct-Reference). |
| \[in\] | sourceBuffer | Source memory to read from. |
| \[in\] | sourceSize | Number of bytes to write. |

> **Returns:** Returns the number of bytes written or zero.

> **Note:** Supports max size of 2^63.

> **See also:** [Writing to the file](Using-Binary-Files#subsection_category_io_binaryfiles_write_writeblock)
