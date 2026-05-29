# fplAudioSettings Struct Reference

Stores audio settings, such as format, device info, callbacks, backend, etc. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplAudioBackendType](group___settings#gac41feaa9de380bc3fff766c37c62579c) | [backend](#ace4c53acc04e27c6672421e28aef3ae8)<br>The targeted backend. |
| [fpl_audio_client_read_callback](group___settings#ga28906cd41149ce74fbbffa31ab3ff2f2) \* | [clientReadCallback](#a90466243b315f6d9ea43b7bf2f23034a)<br>The callback for retrieving audio data from the client. |
| void \* | [clientUserData](#a0ede19fdcd52a80d55865ca098f93d62)<br>User data pointer for client read callback. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [manualLoad](#a92b7de4c2ecb5149c5636458b345c921)<br>Manual loading the audio system by [fplAudioInit()](group___audio#ga1d4338cd2acf0927914a44279d51a830) and unload using [fplAudioRelease()](group___audio#ga72dd4eb3df0a0ce2a1028c75813b28c6). |
| [fplSpecificAudioSettings](unionfpl_specific_audio_settings) | [specific](#af4adcd46dd33ff411656bdb7bd26300b)<br>Specific settings. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [startAuto](#a5a2ee5890f2da43b7477ac0aa45671a1)<br>Start playing of audio samples after platform initialization automatically. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [stopAuto](#a9efc8059b1474ac169ab8d4b4d7ef774)<br>Stop playing of audio samples before platform release automatically. |
| [fplAudioDeviceInfo](structfpl_audio_device_info) | [targetDevice](#a02c7bf8a5c8e455dbbb49f60a87a3c51)<br>The target device. |
| [fplAudioFormat](structfpl_audio_format) | [targetFormat](#a680d8f4252ee1cfd57c7b433f24313d0)<br>The target format. |

<a name="details"></a>
## Detailed Description

Stores audio settings, such as format, device info, callbacks, backend, etc.

The [targetFormat](#a680d8f4252ee1cfd57c7b433f24313d0) field describes the desired audio format. During [fplPlatformInit](group___platform#ga363c31ec4f04f13db0590ecf60581383) / [fplAudioInit](group___audio#ga1d4338cd2acf0927914a44279d51a830) the platform probes backends in a tier-based order, keeping sample rate sacred until the very last tier:

1. Exact match: (sampleRate, channels, type).
2. Sample rate + channels match, type relaxed against the fallback type table.
3. Sample rate + type match, channels relaxed against the fallback channels table.
4. Sample rate match only, channels and type relaxed.
5. Full fallback: rate, channels and type all relaxed.
6. Backend-native: every backend is offered a blank format and may pick whatever its own internal default is (e.g. OSS uses /dev/dsp's reported capabilities). This is the very-last resort when no tier above produced a match.

Definition at line [6461](final__platform__layer_8h_source#l06461) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="ace4c53acc04e27c6672421e28aef3ae8"></a>
## backend

```c
fplAudioBackendType fplAudioSettings::backend
```

The targeted backend.

Definition at line [6473](final__platform__layer_8h_source#l06473) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a90466243b315f6d9ea43b7bf2f23034a"></a>
## clientReadCallback

```c
fpl_audio_client_read_callback* fplAudioSettings::clientReadCallback
```

The callback for retrieving audio data from the client.

Definition at line [6469](final__platform__layer_8h_source#l06469) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a0ede19fdcd52a80d55865ca098f93d62"></a>
## clientUserData

```c
void* fplAudioSettings::clientUserData
```

User data pointer for client read callback.

Definition at line [6471](final__platform__layer_8h_source#l06471) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a92b7de4c2ecb5149c5636458b345c921"></a>
## manualLoad

```c
fpl_b32 fplAudioSettings::manualLoad
```

Manual loading the audio system by [fplAudioInit()](group___audio#ga1d4338cd2acf0927914a44279d51a830) and unload using [fplAudioRelease()](group___audio#ga72dd4eb3df0a0ce2a1028c75813b28c6).

Definition at line [6479](final__platform__layer_8h_source#l06479) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="af4adcd46dd33ff411656bdb7bd26300b"></a>
## specific

```c
fplSpecificAudioSettings fplAudioSettings::specific
```

Specific settings.

Definition at line [6467](final__platform__layer_8h_source#l06467) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a5a2ee5890f2da43b7477ac0aa45671a1"></a>
## startAuto

```c
fpl_b32 fplAudioSettings::startAuto
```

Start playing of audio samples after platform initialization automatically.

Definition at line [6475](final__platform__layer_8h_source#l06475) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a9efc8059b1474ac169ab8d4b4d7ef774"></a>
## stopAuto

```c
fpl_b32 fplAudioSettings::stopAuto
```

Stop playing of audio samples before platform release automatically.

Definition at line [6477](final__platform__layer_8h_source#l06477) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a02c7bf8a5c8e455dbbb49f60a87a3c51"></a>
## targetDevice

```c
fplAudioDeviceInfo fplAudioSettings::targetDevice
```

The target device.

Definition at line [6465](final__platform__layer_8h_source#l06465) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="a680d8f4252ee1cfd57c7b433f24313d0"></a>
## targetFormat

```c
fplAudioFormat fplAudioSettings::targetFormat
```

The target format.

Definition at line [6463](final__platform__layer_8h_source#l06463) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
