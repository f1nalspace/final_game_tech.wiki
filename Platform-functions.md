This category contains structures, enumerations and functions for initializing/releasing the platform. [More...](#details)

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplGetPlatformName](#gaf721f921d4e1793485e7b0873b92bbe2) (const [fplPlatformType](Settings-Configurations#gacd1fb91ca6bc11081b1694e14cae9b04) type)<br>Gets the string representation of the given platform type. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplPlatformResultType](Settings-Configurations#ga2d62d27b8eee7115fa748e8776e1b32b) | [fplGetPlatformResult](#gadbe280d36f4dc5495b041acb4c0bd027) (void)<br>Gets the result type of the platform initialization. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplPlatformType](Settings-Configurations#gacd1fb91ca6bc11081b1694e14cae9b04) | [fplGetPlatformType](#ga49aadcfe9d1031818c9cedfe70e02705) (void)<br>Gets the type of the platform. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplIsPlatformInitialized](#ga36f2765a7882f7ae36f1352910593b6b) (void)<br>Gets a value indicating whether the platform is initialized. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplPlatformInit](#ga363c31ec4f04f13db0590ecf60581383) (const [fplInitFlags](Settings-Configurations#ga293c13e9c1e86f845da8815f01cc254d) initFlags, const [fplSettings](fplSettings-Struct-Reference) \*initSettings)<br>Initializes the platform layer. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplPlatformRelease](#gab7c4dbe38171030081703f71f777f9bd) (void)<br>Releases the resources allocated by the platform layer. |

<a name="details"></a>
## Detailed Description

This category contains structures, enumerations and functions for initializing/releasing the platform.

<a name="doc-func-members"></a>
## Function Documentation

<a name="gaf721f921d4e1793485e7b0873b92bbe2"></a>
## fplGetPlatformName()

```c
fpl_common_api const char * fplGetPlatformName ( const fplPlatformType type)
```

Gets the string representation of the given platform type.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | type | The platform type enumeration value [fplPlatformType](Settings-Configurations#gacd1fb91ca6bc11081b1694e14cae9b04). |

> **Returns:** Returns the string representation for the given platform type
> 
> [fplPlatformType](Settings-Configurations#gacd1fb91ca6bc11081b1694e14cae9b04)
> .

> **See also:** [Get Current Platform Type/Name](Query-Platform-OS-information#section_category_platform_type)

<a name="gadbe280d36f4dc5495b041acb4c0bd027"></a>
## fplGetPlatformResult()

```c
fpl_common_api fplPlatformResultType fplGetPlatformResult ( void )
```

Gets the result type of the platform initialization.

> **Returns:** Returns the platform result type enumeration value
> 
> [fplPlatformResultType](Settings-Configurations#ga2d62d27b8eee7115fa748e8776e1b32b)
> .

> **See also:** [Check platform result](Error-handling-2#section_category_errorhandling_getplatformresult)

<a name="ga49aadcfe9d1031818c9cedfe70e02705"></a>
## fplGetPlatformType()

```c
fpl_common_api fplPlatformType fplGetPlatformType ( void )
```

Gets the type of the platform.

> **Returns:** Returns the
> 
> [fplPlatformType](Settings-Configurations#gacd1fb91ca6bc11081b1694e14cae9b04)
> .

> **See also:** [Get Current Platform Type/Name](Query-Platform-OS-information#section_category_platform_type)

<a name="ga36f2765a7882f7ae36f1352910593b6b"></a>
## fplIsPlatformInitialized()

```c
fpl_common_api bool fplIsPlatformInitialized ( void )
```

Gets a value indicating whether the platform is initialized.

> **Returns:** Returns true if the platform is initialized, false otherwise.

<a name="ga363c31ec4f04f13db0590ecf60581383"></a>
## fplPlatformInit()

```c
fpl_common_api bool fplPlatformInit ( const fplInitFlags initFlags, const fplSettings * initSettings )
```

Initializes the platform layer.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | initFlags | The init flags [fplInitFlags](Settings-Configurations#ga293c13e9c1e86f845da8815f01cc254d) used to enable certain features, like video/audio, etc. |
| \[in\] | initSettings | Reference to the source structure [fplSettings](fplSettings-Struct-Reference), that controls the platform layer behaviors or systems. If null is passed here, default values are used automatically. |

> **Returns:** Returns true when it was successful, false otherwise.

> **Note:** [fplPlatformRelease()](#gab7c4dbe38171030081703f71f777f9bd)
> must be called when you are done! After
> 
> [fplPlatformRelease()](#gab7c4dbe38171030081703f71f777f9bd)
> has been called, you can call this function again if needed.

> **See also:** [Initialization with default settings](Initialization-Release#section_category_initialization_simple)

<a name="gab7c4dbe38171030081703f71f777f9bd"></a>
## fplPlatformRelease()

```c
fpl_common_api void fplPlatformRelease ( void )
```

Releases the resources allocated by the platform layer.

> **Note:** Can only be called when
> 
> [fplPlatformInit()](#ga363c31ec4f04f13db0590ecf60581383)
> was successful.

All threads created by
> 
> [fplThreadCreate()](Threading-and-synchronizations-routines#ga983dbbdf5c5fa3a731402d7b7573690d)
> must have ended before. Threads that still run are waited for up to one second, after that their thread slots are kept and not freed, and a warning is logged.

> **See also:** [Releasing the Platform](Initialization-Release#section_category_initialization_release)
