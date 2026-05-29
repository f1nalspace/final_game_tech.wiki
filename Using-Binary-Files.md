### Table of Contents

- [Reading Files](#section_category_io_binaryfiles_read)
  - [Opening a Binary File](#subsection_category_io_binaryfiles_read_open)
  - [Reading from the file](#subsection_category_io_binaryfiles_read_readblock)
- [Writing Files](#section_category_io_binaryfiles_write)
  - [Creating a Binary File](#subsection_category_io_binaryfiles_write_create)
  - [Writing to the file](#subsection_category_io_binaryfiles_write_writeblock)
- [File Position](#section_category_io_binaryfiles_pos)
  - [Getting the current file position](#subsection_category_io_binaryfiles_pos_get)
  - [Setting the current file position (Seeking)](#subsection_category_io_binaryfiles_pos_set)
- [Default vs 32-bit vs 64-bit](#section_category_io_binaryfiles_32vs64)
  - [Default](#section_category_io_binaryfiles_32vs64_default)
  - [32-bit](#section_category_io_binaryfiles_32vs64_32)
  - [64-bit](#section_category_io_binaryfiles_32vs64_64)

# <a name="section_category_io_binaryfiles_read"></a> Reading Files

## <a name="subsection_category_io_binaryfiles_read_open"></a> Opening a Binary File

To open a binary file, simply declare a [fplFileHandle](fplFileHandle-Struct-Reference) somewhere and call [fplFileOpenBinary()](Files-IO-functions#gafe43b6d33b37fdd1a8f84b2a7b16348f) with a valid UTF-8 path to open it.

```c
 fileHandle;
if (("myimage.jpg", &fileHandle)) {

    // ... read data

    (&fileHandle);
}
```

> **Note:** Call
> 
> [fplFileClose()](Files-IO-functions#gadda084f96c9b7db06950836445d3364b)
> to close a file when you are done.

## <a name="subsection_category_io_binaryfiles_read_readblock"></a> Reading from the file

To read a block of n-bytes from the file starting from the current file position, simply call [fplFileReadBlock()](Files-IO-functions#gaa0a0a93a64140c8dd023cfd433bf215c) with your filehandle and a buffer to read into.

```c
struct jpeg_header; // defined somewhere
 fileHandle;
if (("myimage.jpg", &fileHandle)) {
    size_t read;

    // Read the first 4 characters
    char fourCC[4];
    read = (&fileHandle, 4, fourCC, sizeof(fourCC));
    (read == 4);

    // or

    // Read a JPEG-Header
    jpeg_header jpegHeader;
    size_t read;
    read = (&fileHandle, sizeof(jpegHeader), &jpegHeader, sizeof(jpegHeader));
    (read == sizeof(jpegHeader));
    (&fileHandle);
}
```

# <a name="section_category_io_binaryfiles_write"></a> Writing Files

## <a name="subsection_category_io_binaryfiles_write_create"></a> Creating a Binary File

To create a binary file, simply declare a [fplFileHandle](fplFileHandle-Struct-Reference) somewhere and call [fplFileCreateBinary()](Files-IO-functions#ga2f68ddfa5929509f421b5dd37487c470) with a valid UTF-8 path to open it.

If the file already exists, it will be overwritten automatically.

```c
 fileHandle;
if (("myimage.jpg", &fileHandle)) {

    // ... write data

    (&fileHandle);
}
```

> **Note:** Call
> 
> [fplFileClose()](Files-IO-functions#gadda084f96c9b7db06950836445d3364b)
> to close a file when you are done.

## <a name="subsection_category_io_binaryfiles_write_writeblock"></a> Writing to the file

To write n-bytes of memory into an opened file beginning at the current file position, simply call [fplFileWriteBlock()](Files-IO-functions#gabc864fd588e0095dd71d97b0348f7d79) with your filehandle and the buffer you want to write.

```c
 fileHandle;
char *saveGameFilePath = ...
if ((saveGameFilePath, &fileHandle)) {
    char savegameFourCC[4] = {'S', 'A', 'V', 'E'};
    uint8_t *savegameDataPtr = ...;
    size_t savegameDataSize = ...;

    // Write a savegame
    (&fileHandle, savegameFourCC, 4);
    (&fileHandle, savegameDataPtr, savegameDataSize);

    (&fileHandle);
}
```

# <a name="section_category_io_binaryfiles_pos"></a> File Position

## <a name="subsection_category_io_binaryfiles_pos_get"></a> Getting the current file position

Call [fplFileGetPosition()](Files-IO-functions#gaf19f4cda829907b0f610d99e23ee0afc) to get the current file position from an opened [fplFileHandle](fplFileHandle-Struct-Reference) .

```c
 fileHandle = ...
size_t curPos = (&fileHandle);
```

## <a name="subsection_category_io_binaryfiles_pos_set"></a> Setting the current file position (Seeking)

Call [fplFileSetPosition()](Files-IO-functions#gadbb570098b9dd3669e3293cfd29e8221) to set the current file position on an opened [fplFileHandle](fplFileHandle-Struct-Reference) .

```c
 fileHandle = ...
// Seek 4-bytes forwards from the current position
fplFileSetPosition(&fileHandle, 4, );

// Seek 4-bytes backwards from the current position
(&fileHandle, -4, );

// Seek to the 128-byte from the beginning (Absolute seeking)
(&fileHandle, 128, );

// Seek to the start of the file
(&fileHandle, 0, );

// Seek to the end of the file (Get file length)
size_t fileLength = (&fileHandle, 0, );
```

# <a name="section_category_io_binaryfiles_32vs64"></a> Default vs 32-bit vs 64-bit

There are three versions for file reading/writing and seeking:

- A version which uses uint32_t or int32_t (32-bit only, Limited to 2 GB of file = 2^31).
- A version which uses uint64_t or int64_t (64-bit only, Limited to 2 TB of file = 2^63).
- A default version which uses size_t or intptr_t always and use either the 32-bit or the 64-bit, depending on the compiled CPU-Architecture. See the next sections for more details.

## <a name="section_category_io_binaryfiles_32vs64_default"></a> Default

Uses either 32-bit or the 64-bit, depending on the compiled CPU architecture:

- [fplFileSetPosition()](Files-IO-functions#gadbb570098b9dd3669e3293cfd29e8221) maps to [fplFileSetPosition32()](Files-IO-functions#gaf79196599cf7a1fa10f176d3db035391) or [fplFileSetPosition64()](Files-IO-functions#gad589cc804789f1a38632d675f4c56a00)
- [fplFileGetPosition()](Files-IO-functions#gaf19f4cda829907b0f610d99e23ee0afc) maps to [fplFileGetPosition32()](Files-IO-functions#ga65fd9fc0617fd3eaac962641ee03548a) or [fplFileGetPosition64()](Files-IO-functions#ga5def8b9557f60dbb0e2cce61a6b8203c)
- [fplFileReadBlock()](Files-IO-functions#gaa0a0a93a64140c8dd023cfd433bf215c) maps to [fplFileReadBlock32()](Files-IO-functions#gadccad97ea92e1ba41e43cea415c31146) or [fplFileReadBlock64()](Files-IO-functions#gaff757450ef10b51cd52965170e22d788)
- [fplFileWriteBlock()](Files-IO-functions#gabc864fd588e0095dd71d97b0348f7d79) maps to [fplFileWriteBlock32()](Files-IO-functions#ga9026feddee0a08ee8638ce68b9ba0eff) or [fplFileWriteBlock64()](Files-IO-functions#ga905271a170d6b466bd5b291f127656ee)
- [fplFileGetSizeFromPath()](Files-IO-functions#ga6a1e3c734bad62def8c467aef9e27e8b) maps to [fplFileGetSizeFromPath32()](Files-IO-functions#ga56f17c3e25969305c2cd4bd75e13cd9b) or [fplFileGetSizeFromPath64()](Files-IO-functions#ga196d9f936fcb07a19098526c07d2a8e2)
- [fplFileGetSizeFromHandle()](Files-IO-functions#ga872b7bc85a5ce4b1a36cd7db8d966b62) maps to [fplFileGetSizeFromHandle32()](Files-IO-functions#ga293b749c7ab96c423b2bb234eabfd522) or [fplFileGetSizeFromHandle64()](Files-IO-functions#gaaed70e1a0dd12f81ac6734edbbf329ae)

## <a name="section_category_io_binaryfiles_32vs64_32"></a> 32-bit

Limited to 32-bit:

- [fplFileSetPosition32()](Files-IO-functions#gaf79196599cf7a1fa10f176d3db035391)
- [fplFileGetPosition32()](Files-IO-functions#ga65fd9fc0617fd3eaac962641ee03548a)
- [fplFileReadBlock32()](Files-IO-functions#gadccad97ea92e1ba41e43cea415c31146)
- [fplFileWriteBlock32()](Files-IO-functions#ga9026feddee0a08ee8638ce68b9ba0eff)
- [fplFileGetSizeFromPath32()](Files-IO-functions#ga56f17c3e25969305c2cd4bd75e13cd9b)
- [fplFileGetSizeFromHandle32()](Files-IO-functions#ga293b749c7ab96c423b2bb234eabfd522)

## <a name="section_category_io_binaryfiles_32vs64_64"></a> 64-bit

Up to 2-TB (64-bit):

- [fplFileSetPosition64()](Files-IO-functions#gad589cc804789f1a38632d675f4c56a00)
- [fplFileGetPosition64()](Files-IO-functions#ga5def8b9557f60dbb0e2cce61a6b8203c)
- [fplFileReadBlock64()](Files-IO-functions#gaff757450ef10b51cd52965170e22d788)
- [fplFileWriteBlock64()](Files-IO-functions#ga905271a170d6b466bd5b291f127656ee)
- [fplFileGetSizeFromPath64()](Files-IO-functions#ga196d9f936fcb07a19098526c07d2a8e2)
- [fplFileGetSizeFromHandle64()](Files-IO-functions#gaaed70e1a0dd12f81ac6734edbbf329ae)
