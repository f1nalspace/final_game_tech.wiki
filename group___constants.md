# Constants

This category contains constants. [More...](#details)

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [FPL_FILE_EXT_SEPARATOR](#gac2e8536b0df903b52e382042dcf437f2)<br>File extension character. |
| #define | [FPL_MAX_BUFFER_LENGTH](#ga8e0c4a6de2c0f2922311a2ef3c7a167f)<br>Maximum length of an internal buffer (in bytes). |
| #define | [FPL_MAX_FILENAME_LENGTH](#ga24d23ca724032fbd63394e69145d94ad)<br>Maximum length of a filename. |
| #define | [FPL_MAX_NAME_LENGTH](#ga4cf691631ae5a1194af899af9a131918)<br>Maximum length of a name (in characters). |
| #define | [FPL_MAX_PATH_LENGTH](#ga1f6384c575b49f7ba7e746fab06e2f98)<br>Maximum length of a path. |
| #define | [FPL_PATH_SEPARATOR](#ga45dd5d13948ddfe20d2857808c9f6765)<br>Path separator character. |

<a name="details"></a>
## Detailed Description

This category contains constants.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="gac2e8536b0df903b52e382042dcf437f2"></a>
## FPL_FILE_EXT_SEPARATOR

```c
#define FPL_FILE_EXT_SEPARATOR
```

File extension character.

Definition at line [4600](final__platform__layer_8h_source#l04600) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga8e0c4a6de2c0f2922311a2ef3c7a167f"></a>
## FPL_MAX_BUFFER_LENGTH

```c
#define FPL_MAX_BUFFER_LENGTH
```

Maximum length of an internal buffer (in bytes).

Definition at line [4612](final__platform__layer_8h_source#l04612) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga24d23ca724032fbd63394e69145d94ad"></a>
## FPL_MAX_FILENAME_LENGTH

```c
#define FPL_MAX_FILENAME_LENGTH
```

Maximum length of a filename.

> **Note:** On Windows this is
> 
> MAX_PATH
> (260) when
> 
> MAX_PATH
> is visible at preprocess time, otherwise hard-coded to 260. On POSIX it is 512.

Definition at line [4581](final__platform__layer_8h_source#l04581) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga4cf691631ae5a1194af899af9a131918"></a>
## FPL_MAX_NAME_LENGTH

```c
#define FPL_MAX_NAME_LENGTH
```

Maximum length of a name (in characters).

Definition at line [4606](final__platform__layer_8h_source#l04606) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga1f6384c575b49f7ba7e746fab06e2f98"></a>
## FPL_MAX_PATH_LENGTH

```c
#define FPL_MAX_PATH_LENGTH
```

Maximum length of a path.

> **Note:** On Windows this is
> 
> MAX_PATH \* 2
> (520) and on POSIX it is 2048. Internal Win32 path buffers are sized by this constant, so paths longer than
> 
> MAX_PATH
> are not supported on Windows. The Windows long-path prefix
> 
> \\\\?\\\\endiskip
> is intentionally not used by FPL — callers that need long-path support must work around this at the application level.

Definition at line [4588](final__platform__layer_8h_source#l04588) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ga45dd5d13948ddfe20d2857808c9f6765"></a>
## FPL_PATH_SEPARATOR

```c
#define FPL_PATH_SEPARATOR
```

Path separator character.

Definition at line [4594](final__platform__layer_8h_source#l04594) of file [final_platform_layer.h](final__platform__layer_8h_source).
