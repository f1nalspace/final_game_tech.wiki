# Localization functions

This category contains functions for getting information about current locale. [More...](#details)

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplLocaleFormat](#ga1718e8250860f1102172c2de816af8b8) { [fplLocaleFormat_None](#gga1718e8250860f1102172c2de816af8b8aabff0d69e8a2c77b6b74d605fd331756) , [fplLocaleFormat_ISO639](#gga1718e8250860f1102172c2de816af8b8a6607d77f1817e964460a761210fe2896) }<br>An enumeration of locale formats. [More...](#ga1718e8250860f1102172c2de816af8b8) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplGetInputLocale](#ga9199cdfb6fbee37b34eb8db6098d63dc) (const [fplLocaleFormat](#ga1718e8250860f1102172c2de816af8b8) targetFormat, char \*buffer, const size_t maxBufferLen)<br>Gets the input locale in the given target format. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplGetSystemLocale](#gaf450349b19173115683fb0b6ca611edd) (const [fplLocaleFormat](#ga1718e8250860f1102172c2de816af8b8) targetFormat, char \*buffer, const size_t maxBufferLen)<br>Gets the system locale in the given target format. |
| [fpl_platform_api](group___storage_class_idents#gaa8f306dc44b7fa9ce8937e3c059483e0) size_t | [fplGetUserLocale](#gac0100ca1ec427ce4eb57f43588dd7439) (const [fplLocaleFormat](#ga1718e8250860f1102172c2de816af8b8) targetFormat, char \*buffer, const size_t maxBufferLen)<br>Gets the user locale in the given target format. |

<a name="details"></a>
## Detailed Description

This category contains functions for getting information about current locale.

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="ga1718e8250860f1102172c2de816af8b8"></a>
## fplLocaleFormat

```c
enum fplLocaleFormat
```

An enumeration of locale formats.

| Name | Description |
|---|---|
| <a name="gga1718e8250860f1102172c2de816af8b8aabff0d69e8a2c77b6b74d605fd331756"></a>fplLocaleFormat_None | No locale format. |
| <a name="gga1718e8250860f1102172c2de816af8b8a6607d77f1817e964460a761210fe2896"></a>fplLocaleFormat_ISO639 | ISO-639 format (de-DE, en-US, etc.). |

Definition at line [10708](final__platform__layer_8h_source#l10708) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga9199cdfb6fbee37b34eb8db6098d63dc"></a>
## fplGetInputLocale()

```c
fpl_platform_api size_t fplGetInputLocale ( const fplLocaleFormat targetFormat, char * buffer, const size_t maxBufferLen )
```

Gets the input locale in the given target format.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | targetFormat | Target locale format value [fplLocaleFormat](#ga1718e8250860f1102172c2de816af8b8). |
| \[out\] | buffer | Reference to the target string buffer for writing the locale into. |
| \[in\] | maxBufferLen | The maximum length of the buffer. |

> **Returns:** The number of required/written characters, excluding the null-terminator.

<a name="gaf450349b19173115683fb0b6ca611edd"></a>
## fplGetSystemLocale()

```c
fpl_platform_api size_t fplGetSystemLocale ( const fplLocaleFormat targetFormat, char * buffer, const size_t maxBufferLen )
```

Gets the system locale in the given target format.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | targetFormat | Target locale format value [fplLocaleFormat](#ga1718e8250860f1102172c2de816af8b8). |
| \[out\] | buffer | Reference to the target string buffer for writing the locale into. |
| \[in\] | maxBufferLen | The maximum length of the buffer. |

> **Returns:** The number of required/written characters, excluding the null-terminator.

<a name="gac0100ca1ec427ce4eb57f43588dd7439"></a>
## fplGetUserLocale()

```c
fpl_platform_api size_t fplGetUserLocale ( const fplLocaleFormat targetFormat, char * buffer, const size_t maxBufferLen )
```

Gets the user locale in the given target format.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | targetFormat | Target locale format value [fplLocaleFormat](#ga1718e8250860f1102172c2de816af8b8). |
| \[out\] | buffer | Reference to the target string buffer for writing the locale into. |
| \[in\] | maxBufferLen | The maximum length of the buffer. |

> **Returns:** The number of required/written characters, excluding the null-terminator.
