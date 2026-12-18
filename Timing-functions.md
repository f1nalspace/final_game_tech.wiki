This category contains functions for time comparisons. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplDateTime](fplDateTime-Struct-Reference)<br>Stores a date and time with milliseconds, including the UTC offset. [More...](fplDateTime-Struct-Reference#details) |
| struct | [fplDateTimeCreationResult](fplDateTimeCreationResult-Struct-Reference)<br>Stores the result of a date time creation. [More...](fplDateTimeCreationResult-Struct-Reference#details) |
| struct | [fplDateTimeResult](fplDateTimeResult-Struct-Reference)<br>Stores the components for a date and time, that may be computed from a date time stamp. [More...](fplDateTimeResult-Struct-Reference#details) |
| union | [fplTimestamp](fplTimestamp-Union-Reference)<br>Stores a timestamp, used for delta measurements only. [More...](fplTimestamp-Union-Reference#details) |

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [FPL_TIMEOUT_INFINITE](#gaf236050575a2727d21fbf32e37329c90)<br>Infinite timeout constant. |

### <a name="typedef-members"></a> Typedefs

| Type | Name |
|---|---|
| typedef uint64_t | [fplMilliseconds](#ga453566dc2f642c873aaadd393e965cb6)<br>A type definition for milliseconds (64-bit). |
| typedef double | [fplSeconds](#ga76067a9f854de0457f170d60004253ce)<br>A type definition for seconds (64-bit). |
| typedef uint32_t | [fplTimeoutValue](#gad91f3d82ba0b84047164730bb7ae7ebd)<br>A type definition for a timeout value in milliseconds. |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplDateTimeErrors](#gac4fcb2442ccecf56701ce972c62c5ab7) { <br> [fplDateTimeErrors_None](#ggac4fcb2442ccecf56701ce972c62c5ab7a823c9ed8ec2865e4dc8ad2e74d9631b5) , [fplDateTimeErrors_InvalidYear](#ggac4fcb2442ccecf56701ce972c62c5ab7a4156bbcd46fa317de48597f444835b7d) , [fplDateTimeErrors_InvalidMonth](#ggac4fcb2442ccecf56701ce972c62c5ab7a1b05b6e10057987e4635f9da438095cb) , [fplDateTimeErrors_InvalidDay](#ggac4fcb2442ccecf56701ce972c62c5ab7adff987df39b095a33ad2da44eff7ff35) , <br> [fplDateTimeErrors_InvalidHour](#ggac4fcb2442ccecf56701ce972c62c5ab7aa140b1263ba9ba6f8230397abca6e580) , [fplDateTimeErrors_InvalidMinute](#ggac4fcb2442ccecf56701ce972c62c5ab7adfec8696de14e66df2b83afebf326a27) , [fplDateTimeErrors_InvalidSecond](#ggac4fcb2442ccecf56701ce972c62c5ab7a3d9873bdfea86a813d8924d07f521668) <br> }<br>Defines the date time error flags. [More...](#gac4fcb2442ccecf56701ce972c62c5ab7) |
| enum | [fplDateTimeType](#gafa14df57b3b3f4048874c78b7ccafff1) { [fplDateTimeType_UTC](#ggafa14df57b3b3f4048874c78b7ccafff1a2335c413ae0422f1ef3cf26bc036a533) , [fplDateTimeType_Local](#ggafa14df57b3b3f4048874c78b7ccafff1a015d69e3e48a5d65a10c1d8339563bef) }<br>Defines the date time types. [More...](#gafa14df57b3b3f4048874c78b7ccafff1) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplDateTimeCreationResult](fplDateTimeCreationResult-Struct-Reference) | [fplDateTimeCreate](#ga19fc45fb6928f176a23341e51bc0f20f) (const uint16_t year, const uint8_t month, const uint8_t day, const uint8_t hour, const uint8_t minute, const uint8_t second, const uint16_t millisecond, const int32_t utcOffset)<br>Creates a date time from the specified date time components and UTC offset. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplDateTime](fplDateTime-Struct-Reference) | [fplDateTimeQuery](#ga3494fd08a05bf7703e86947f75c9d14f) (const [fplDateTimeType](#gafa14df57b3b3f4048874c78b7ccafff1) type)<br>Gets the current date and time in the specified format (UTC or local). |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplDateTimeResult](fplDateTimeResult-Struct-Reference) | [fplFormatDateTime](#gad8fbbda17eb19651b3235af11158f04a) (const [fplDateTime](fplDateTime-Struct-Reference) dateTime, const [fplDateTimeType](#gafa14df57b3b3f4048874c78b7ccafff1) type)<br>Formats the date time into the specified format as a [fplDateTimeResult](fplDateTimeResult-Struct-Reference). |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplMilliseconds](#ga453566dc2f642c873aaadd393e965cb6) | [fplMillisecondsQuery](#gaed9c083aa1a30ae63c557e076e978a28) (void)<br>Gets the current system clock in milliseconds, since some fixed starting point (OS start, System start, etc.), used for time delta measurements only. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplSeconds](#ga76067a9f854de0457f170d60004253ce) | [fplTimestampElapsed](#ga9964f0320cfe60f005ce3bc1b82e3f3b) (const [fplTimestamp](fplTimestamp-Union-Reference) start, const [fplTimestamp](fplTimestamp-Union-Reference) finish)<br>Gets the delta value from two [fplTimestamp](fplTimestamp-Union-Reference) values in seconds. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) [fplTimestamp](fplTimestamp-Union-Reference) | [fplTimestampQuery](#ga64870823edd4254e619653c8873b43fe) (void)<br>Gets the current [fplTimestamp](fplTimestamp-Union-Reference) with most precision, used for time delta measurements only. |

<a name="details"></a>
## Detailed Description

This category contains functions for time comparisons.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="gaf236050575a2727d21fbf32e37329c90"></a>
## FPL_TIMEOUT_INFINITE

```c
#define FPL_TIMEOUT_INFINITE
```

Infinite timeout constant.

Definition at line [5259](final-platform-layer-h#l05259) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-typedef-members"></a>
## Typedef Documentation

<a name="ga453566dc2f642c873aaadd393e965cb6"></a>
## fplMilliseconds

```c
typedef uint64_t fplMilliseconds
```

A type definition for milliseconds (64-bit).

Definition at line [5271](final-platform-layer-h#l05271) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga76067a9f854de0457f170d60004253ce"></a>
## fplSeconds

```c
typedef double fplSeconds
```

A type definition for seconds (64-bit).

Definition at line [5265](final-platform-layer-h#l05265) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gad91f3d82ba0b84047164730bb7ae7ebd"></a>
## fplTimeoutValue

```c
typedef uint32_t fplTimeoutValue
```

A type definition for a timeout value in milliseconds.

Definition at line [5253](final-platform-layer-h#l05253) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="gac4fcb2442ccecf56701ce972c62c5ab7"></a>
## fplDateTimeErrors

```c
enum fplDateTimeErrors
```

Defines the date time error flags.

| Name | Description |
|---|---|
| <a name="ggac4fcb2442ccecf56701ce972c62c5ab7a823c9ed8ec2865e4dc8ad2e74d9631b5"></a>fplDateTimeErrors_None | No error. |
| <a name="ggac4fcb2442ccecf56701ce972c62c5ab7a4156bbcd46fa317de48597f444835b7d"></a>fplDateTimeErrors_InvalidYear | Invalid year, expected range is 1970 or higher. |
| <a name="ggac4fcb2442ccecf56701ce972c62c5ab7a1b05b6e10057987e4635f9da438095cb"></a>fplDateTimeErrors_InvalidMonth | Invalid month, expected range is 1-12. |
| <a name="ggac4fcb2442ccecf56701ce972c62c5ab7adff987df39b095a33ad2da44eff7ff35"></a>fplDateTimeErrors_InvalidDay | Invalid day, expected range is 1-31. |
| <a name="ggac4fcb2442ccecf56701ce972c62c5ab7aa140b1263ba9ba6f8230397abca6e580"></a>fplDateTimeErrors_InvalidHour | Invalid hour, expected range is 0-23. |
| <a name="ggac4fcb2442ccecf56701ce972c62c5ab7adfec8696de14e66df2b83afebf326a27"></a>fplDateTimeErrors_InvalidMinute | Invalid minute, expected range is 0-59. |
| <a name="ggac4fcb2442ccecf56701ce972c62c5ab7a3d9873bdfea86a813d8924d07f521668"></a>fplDateTimeErrors_InvalidSecond | Invalid second, expected range is 0-59. |

Definition at line [5324](final-platform-layer-h#l05324) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gafa14df57b3b3f4048874c78b7ccafff1"></a>
## fplDateTimeType

```c
enum fplDateTimeType
```

Defines the date time types.

| Name | Description |
|---|---|
| <a name="ggafa14df57b3b3f4048874c78b7ccafff1a2335c413ae0422f1ef3cf26bc036a533"></a>fplDateTimeType_UTC | UTC type (+0). |
| <a name="ggafa14df57b3b3f4048874c78b7ccafff1a015d69e3e48a5d65a10c1d8339563bef"></a>fplDateTimeType_Local | Local type (+/- offset). |

Definition at line [5299](final-platform-layer-h#l05299) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga19fc45fb6928f176a23341e51bc0f20f"></a>
## fplDateTimeCreate()

```c
fpl_common_api fplDateTimeCreationResult fplDateTimeCreate ( const uint16_t year, const uint8_t month, const uint8_t day, const uint8_t hour, const uint8_t minute, const uint8_t second, const uint16_t millisecond, const int32_t utcOffset )
```

Creates a date time from the specified date time components and UTC offset.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | year | The year starting from 1970. |
| \[in\] | month | The month in range of 1-12. |
| \[in\] | day | The day in range of 1-31. |
| \[in\] | hour | The hour in range of 0-23. |
| \[in\] | minute | The minute in range of 0-59. |
| \[in\] | second | The second in range of 0-59. |
| \[in\] | millisecond | The millisecond in range of 0-999. |
| \[in\] | utcOffset | The UTC offset in minutes. |

> **Returns:** Returns the created date time structure as
> 
> [fplDateTime](fplDateTime-Struct-Reference)
> .

> **Note:** If invalid arguments are passed, an empty date time is returned instead.

<a name="ga3494fd08a05bf7703e86947f75c9d14f"></a>
## fplDateTimeQuery()

```c
fpl_platform_api fplDateTime fplDateTimeQuery ( const fplDateTimeType type)
```

Gets the current date and time in the specified format (UTC or local).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | type | The target date time format as [fplDateTimeType](#gafa14df57b3b3f4048874c78b7ccafff1). |

> **Returns:** Returns the date time structure as
> 
> [fplDateTime](fplDateTime-Struct-Reference)
> .

<a name="gad8fbbda17eb19651b3235af11158f04a"></a>
## fplFormatDateTime()

```c
fpl_platform_api fplDateTimeResult fplFormatDateTime ( const fplDateTime dateTime, const fplDateTimeType type )
```

Formats the date time into the specified format as a [fplDateTimeResult](fplDateTimeResult-Struct-Reference).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | dateTime | The date time as [fplDateTime](fplDateTime-Struct-Reference). |
| \[in\] | type | The target date time format as [fplDateTimeType](#gafa14df57b3b3f4048874c78b7ccafff1). |

> **Returns:** Returns the computed date time fields as
> 
> [fplDateTimeResult](fplDateTimeResult-Struct-Reference)
> .

<a name="gaed9c083aa1a30ae63c557e076e978a28"></a>
## fplMillisecondsQuery()

```c
fpl_platform_api fplMilliseconds fplMillisecondsQuery ( void )
```

Gets the current system clock in milliseconds, since some fixed starting point (OS start, System start, etc.), used for time delta measurements only.

> **Returns:** Returns the number of milliseconds as
> 
> [fplMilliseconds](#ga453566dc2f642c873aaadd393e965cb6)
> .

<a name="ga9964f0320cfe60f005ce3bc1b82e3f3b"></a>
## fplTimestampElapsed()

```c
fpl_platform_api fplSeconds fplTimestampElapsed ( const fplTimestamp start, const fplTimestamp finish )
```

Gets the delta value from two [fplTimestamp](fplTimestamp-Union-Reference) values in seconds.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | start | The starting [fplTimestamp](fplTimestamp-Union-Reference). |
| \[in\] | finish | The ending [fplTimestamp](fplTimestamp-Union-Reference). |

> **Returns:** Returns the resulting elapsed time in seconds as
> 
> [fplSeconds](#ga76067a9f854de0457f170d60004253ce)
> , negative when finish was taken before start.

<a name="ga64870823edd4254e619653c8873b43fe"></a>
## fplTimestampQuery()

```c
fpl_platform_api fplTimestamp fplTimestampQuery ( void )
```

Gets the current [fplTimestamp](fplTimestamp-Union-Reference) with most precision, used for time delta measurements only.

> **Returns:** Returns the resulting
> 
> [fplTimestamp](fplTimestamp-Union-Reference)
> .

> **Note:** Use
> 
> [fplTimestampElapsed()](#ga9964f0320cfe60f005ce3bc1b82e3f3b)
> to get the elapsed time.

Works without
> 
> [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)
> too, so a timestamp taken before it can be compared with one taken after it.
