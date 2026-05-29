# fplAudioFormat Struct Reference

Stores audio format properties, such as type, sample rate, channels, etc. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| uint32_t | [bufferSizeInFrames](#aa7a0acfbf21238de1692b5d496e54659)<br>Buffer size in frames (uses default when zero, first choice). |
| uint32_t | [bufferSizeInMilliseconds](#a60b0901e73c915924f3cff586c747f18)<br>Buffer size in milliseconds (uses default when zero, second choice). |
| [fplAudioChannelLayout](group___settings#gaf850039ce502362733468fea366cda55) | [channelLayout](#a99361b2d9ab66bce9c268935526f0432)<br>Audio channel layout (uses default when auto). |
| uint16_t | [channels](#a90722debcaa80ec94604fe337d5e6e21)<br>Number of channels (uses default when zero). |
| [fplAudioDefaultFields](group___settings#gaba6abc83520fe2b1e3f7ddeca898d99a) | [defaultFields](#a75ffb93d42cc3d819ed8acd3cf7e538c)<br>Audio default fields flags. |
| [fplAudioMode](group___settings#ga12cd2fd91607175630e7db218d0dc932) | [mode](#a2bb1ddf0836560ff7c7a83595a9d7598)<br>Audio mode. |
| uint16_t | [periods](#a737619232ddcbeeb76c1e51e868d356f)<br>Number of periods (uses default when zero). |
| uint32_t | [sampleRate](#ab92f6bb1d35ec6e13c5a8d4b00b41d13)<br>Samples per second (uses default when zero). |
| [fplAudioFormatType](group___settings#ga42197b1f5a01f861512df14fd9083589) | [type](#a9c67aacde20c3c77b2680e64780da36c)<br>Audio format (uses default when zero). |

<a name="details"></a>
## Detailed Description

Stores audio format properties, such as type, sample rate, channels, etc.

Definition at line [6284](final__platform__layer_8h_source#l06284) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="aa7a0acfbf21238de1692b5d496e54659"></a>
## bufferSizeInFrames

```c
uint32_t fplAudioFormat::bufferSizeInFrames
```

Buffer size in frames (uses default when zero, first choice).

Definition at line [6288](final__platform__layer_8h_source#l06288) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a60b0901e73c915924f3cff586c747f18"></a>
## bufferSizeInMilliseconds

```c
uint32_t fplAudioFormat::bufferSizeInMilliseconds
```

Buffer size in milliseconds (uses default when zero, second choice).

Definition at line [6290](final__platform__layer_8h_source#l06290) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a99361b2d9ab66bce9c268935526f0432"></a>
## channelLayout

```c
fplAudioChannelLayout fplAudioFormat::channelLayout
```

Audio channel layout (uses default when auto).

Definition at line [6300](final__platform__layer_8h_source#l06300) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a90722debcaa80ec94604fe337d5e6e21"></a>
## channels

```c
uint16_t fplAudioFormat::channels
```

Number of channels (uses default when zero).

Definition at line [6292](final__platform__layer_8h_source#l06292) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a75ffb93d42cc3d819ed8acd3cf7e538c"></a>
## defaultFields

```c
fplAudioDefaultFields fplAudioFormat::defaultFields
```

Audio default fields flags.

Definition at line [6296](final__platform__layer_8h_source#l06296) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a2bb1ddf0836560ff7c7a83595a9d7598"></a>
## mode

```c
fplAudioMode fplAudioFormat::mode
```

Audio mode.

Definition at line [6302](final__platform__layer_8h_source#l06302) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a737619232ddcbeeb76c1e51e868d356f"></a>
## periods

```c
uint16_t fplAudioFormat::periods
```

Number of periods (uses default when zero).

Definition at line [6294](final__platform__layer_8h_source#l06294) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ab92f6bb1d35ec6e13c5a8d4b00b41d13"></a>
## sampleRate

```c
uint32_t fplAudioFormat::sampleRate
```

Samples per second (uses default when zero).

Definition at line [6286](final__platform__layer_8h_source#l06286) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a9c67aacde20c3c77b2680e64780da36c"></a>
## type

```c
fplAudioFormatType fplAudioFormat::type
```

Audio format (uses default when zero).

Definition at line [6298](final__platform__layer_8h_source#l06298) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
