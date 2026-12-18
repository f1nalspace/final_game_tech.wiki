Container storing the capabilities of an x86 CPU. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| bool | [hasADX](#aa445811a58c92b8db857857205c9ee09)<br>Has ADX support. |
| bool | [hasAES_NI](#aac52b943f3fd67819841851d527d4a60)<br>Has AES-NI support. |
| bool | [hasAVX](#a654e64c9b521b1a4087a1c909cf8eb21)<br>Has AVX support. |
| bool | [hasAVX2](#a73baf406890707087517e8962a7707f5)<br>Has AVX2 support. |
| bool | [hasAVX512](#a7cad9683362d07d2c7c23a173baa0350)<br>Has AVX512F (foundation) support. |
| bool | [hasAVX512BW](#a639dfab06896b07d54ec7b7a793a2b96)<br>Has AVX512BW support (byte and word instructions). |
| bool | [hasAVX512VBMI](#ad3a4df31dec21743de0a68240256c647)<br>Has AVX512VBMI support (byte permutes such as vpermb and vpermi2b). |
| bool | [hasAVX512VL](#ad64cf7197cd6bb52fd380ddbc5ee6748)<br>Has AVX512VL support (AVX-512 instructions on 128 and 256 bit registers). |
| bool | [hasBMI1](#aa16d074832c0b78cb5efea092fb3c48e)<br>Has BMI1 support. |
| bool | [hasBMI2](#ac2a07954845edbb325a4acd3e8893f3f)<br>Has BMI2 support. |
| bool | [hasEM64T](#a763bcc64352f3c9de23093784f75d290)<br>Has EM64T support. |
| bool | [hasF16C](#ade4beb7e72b4d7d34f9b192c4f4ec0a0)<br>Has F16C support. |
| bool | [hasFMA3](#af3b9d1bc549ff2afd4c40e008fb06852)<br>Has FMA3 support. |
| bool | [hasMMX](#acbdf3ee431c322d13964aedf2c663e85)<br>MMX support. |
| bool | [hasSHA](#ac6ac5124d6422e64b343515be006f48f)<br>Has SHA support. |
| bool | [hasSSE](#a39395dd502f1e7ec03eae4c600b2b4a6)<br>Has SSE support. |
| bool | [hasSSE2](#aad690629936930443489b062e4df3479)<br>Has SSE2 support. |
| bool | [hasSSE3](#a812eb82ab5421bf8dd28abb681b498c7)<br>Has SSE3 support. |
| bool | [hasSSE4_1](#a78d5c30213545ed24471b4b94af1c337)<br>Has SSE4.1 support. |
| bool | [hasSSE4_2](#a253f370a2425de84f6cb4386f648210f)<br>Has SSE4.2 support. |
| bool | [hasSSSE3](#a620f0ae19ee54c126b232ca712c35e77)<br>Has SSSE3 support. |

<a name="details"></a>
## Detailed Description

Container storing the capabilities of an x86 CPU.

Definition at line [6188](final-platform-layer-h#l06188) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="aa445811a58c92b8db857857205c9ee09"></a>
## hasADX

```c
bool fplX86CPUCapabilities::hasADX
```

Has ADX support.

Definition at line [6228](final-platform-layer-h#l06228) of file [final_platform_layer.h](final-platform-layer-h).

<a name="aac52b943f3fd67819841851d527d4a60"></a>
## hasAES_NI

```c
bool fplX86CPUCapabilities::hasAES_NI
```

Has AES-NI support.

Definition at line [6220](final-platform-layer-h#l06220) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a654e64c9b521b1a4087a1c909cf8eb21"></a>
## hasAVX

```c
bool fplX86CPUCapabilities::hasAVX
```

Has AVX support.

Definition at line [6204](final-platform-layer-h#l06204) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a73baf406890707087517e8962a7707f5"></a>
## hasAVX2

```c
bool fplX86CPUCapabilities::hasAVX2
```

Has AVX2 support.

Definition at line [6206](final-platform-layer-h#l06206) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a7cad9683362d07d2c7c23a173baa0350"></a>
## hasAVX512

```c
bool fplX86CPUCapabilities::hasAVX512
```

Has AVX512F (foundation) support.

Definition at line [6208](final-platform-layer-h#l06208) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a639dfab06896b07d54ec7b7a793a2b96"></a>
## hasAVX512BW

```c
bool fplX86CPUCapabilities::hasAVX512BW
```

Has AVX512BW support (byte and word instructions).

Definition at line [6210](final-platform-layer-h#l06210) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ad3a4df31dec21743de0a68240256c647"></a>
## hasAVX512VBMI

```c
bool fplX86CPUCapabilities::hasAVX512VBMI
```

Has AVX512VBMI support (byte permutes such as vpermb and vpermi2b).

Definition at line [6214](final-platform-layer-h#l06214) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ad64cf7197cd6bb52fd380ddbc5ee6748"></a>
## hasAVX512VL

```c
bool fplX86CPUCapabilities::hasAVX512VL
```

Has AVX512VL support (AVX-512 instructions on 128 and 256 bit registers).

Definition at line [6212](final-platform-layer-h#l06212) of file [final_platform_layer.h](final-platform-layer-h).

<a name="aa16d074832c0b78cb5efea092fb3c48e"></a>
## hasBMI1

```c
bool fplX86CPUCapabilities::hasBMI1
```

Has BMI1 support.

Definition at line [6224](final-platform-layer-h#l06224) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ac2a07954845edbb325a4acd3e8893f3f"></a>
## hasBMI2

```c
bool fplX86CPUCapabilities::hasBMI2
```

Has BMI2 support.

Definition at line [6226](final-platform-layer-h#l06226) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a763bcc64352f3c9de23093784f75d290"></a>
## hasEM64T

```c
bool fplX86CPUCapabilities::hasEM64T
```

Has EM64T support.

Definition at line [6218](final-platform-layer-h#l06218) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ade4beb7e72b4d7d34f9b192c4f4ec0a0"></a>
## hasF16C

```c
bool fplX86CPUCapabilities::hasF16C
```

Has F16C support.

Definition at line [6230](final-platform-layer-h#l06230) of file [final_platform_layer.h](final-platform-layer-h).

<a name="af3b9d1bc549ff2afd4c40e008fb06852"></a>
## hasFMA3

```c
bool fplX86CPUCapabilities::hasFMA3
```

Has FMA3 support.

Definition at line [6216](final-platform-layer-h#l06216) of file [final_platform_layer.h](final-platform-layer-h).

<a name="acbdf3ee431c322d13964aedf2c663e85"></a>
## hasMMX

```c
bool fplX86CPUCapabilities::hasMMX
```

MMX support.

Definition at line [6190](final-platform-layer-h#l06190) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ac6ac5124d6422e64b343515be006f48f"></a>
## hasSHA

```c
bool fplX86CPUCapabilities::hasSHA
```

Has SHA support.

Definition at line [6222](final-platform-layer-h#l06222) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a39395dd502f1e7ec03eae4c600b2b4a6"></a>
## hasSSE

```c
bool fplX86CPUCapabilities::hasSSE
```

Has SSE support.

Definition at line [6192](final-platform-layer-h#l06192) of file [final_platform_layer.h](final-platform-layer-h).

<a name="aad690629936930443489b062e4df3479"></a>
## hasSSE2

```c
bool fplX86CPUCapabilities::hasSSE2
```

Has SSE2 support.

Definition at line [6194](final-platform-layer-h#l06194) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a812eb82ab5421bf8dd28abb681b498c7"></a>
## hasSSE3

```c
bool fplX86CPUCapabilities::hasSSE3
```

Has SSE3 support.

Definition at line [6196](final-platform-layer-h#l06196) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a78d5c30213545ed24471b4b94af1c337"></a>
## hasSSE4_1

```c
bool fplX86CPUCapabilities::hasSSE4_1
```

Has SSE4.1 support.

Definition at line [6200](final-platform-layer-h#l06200) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a253f370a2425de84f6cb4386f648210f"></a>
## hasSSE4_2

```c
bool fplX86CPUCapabilities::hasSSE4_2
```

Has SSE4.2 support.

Definition at line [6202](final-platform-layer-h#l06202) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a620f0ae19ee54c126b232ca712c35e77"></a>
## hasSSSE3

```c
bool fplX86CPUCapabilities::hasSSSE3
```

Has SSSE3 support.

Definition at line [6198](final-platform-layer-h#l06198) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
