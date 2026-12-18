This category contains functions for start/stop playing audio and retrieving/changing some audio-related settings. [More...](#details)

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplAudioResultType](#gad814735047565e65d0d719fa82bef55e) { <br> [fplAudioResultType_None](#ggad814735047565e65d0d719fa82bef55ea6df9ba1df1a1ea9c1c39d434845cbe94) , [fplAudioResultType_Success](#ggad814735047565e65d0d719fa82bef55ea73a06176737c8595b25649c3e14872e9) , [fplAudioResultType_InvalidArguments](#ggad814735047565e65d0d719fa82bef55ea957ad6b6ce78ced4804db55b8c5a2287) , [fplAudioResultType_SystemNotInitialized](#ggad814735047565e65d0d719fa82bef55eae5c3cb5998c1a7d4f083b48ac115afa5) , <br> [fplAudioResultType_DeviceNotInitialized](#ggad814735047565e65d0d719fa82bef55ea558932e71300f3964803167cb9d858eb) , [fplAudioResultType_DeviceAlreadyStopped](#ggad814735047565e65d0d719fa82bef55ea55a695e5e1c77ca7dd46c65dd344c0d9) , [fplAudioResultType_DeviceAlreadyStarted](#ggad814735047565e65d0d719fa82bef55eafbed7f4d3704b6f531e8a68007de8f10) , [fplAudioResultType_DeviceBusy](#ggad814735047565e65d0d719fa82bef55ea052db176ede3f1d579c2cd75363e3dd1) , <br> [fplAudioResultType_DeviceFailure](#ggad814735047565e65d0d719fa82bef55eac438670be86b94afe3320046d54a2520) , [fplAudioResultType_NoDeviceFound](#ggad814735047565e65d0d719fa82bef55ea422dea41474fd996e662fab878f87726) , [fplAudioResultType_DeviceByIdNotFound](#ggad814735047565e65d0d719fa82bef55ea3fc9b4531823e0de2371ff6f712e284e) , [fplAudioResultType_ApiFailed](#ggad814735047565e65d0d719fa82bef55eae63c221a1bf83edf114cbdedb84012c2) , <br> [fplAudioResultType_PlatformNotInitialized](#ggad814735047565e65d0d719fa82bef55ea0a0bcbecd73a50af55f74e86cd182414) , [fplAudioResultType_BackendAlreadyInitialized](#ggad814735047565e65d0d719fa82bef55ea4360a18f4c09ad0a445af3beaef104e7) , [fplAudioResultType_NoBackendsFound](#ggad814735047565e65d0d719fa82bef55ea388a14d0ccd395c083c5d7eb32df2618) , [fplAudioResultType_UnsetAudioFormat](#ggad814735047565e65d0d719fa82bef55eaca64d596ff3c811ed1630170d5ffd603) , <br> [fplAudioResultType_UnsetAudioChannels](#ggad814735047565e65d0d719fa82bef55ea6d4cd46df7b3cec06c40e7d3b29254a3) , [fplAudioResultType_UnsetAudioSampleRate](#ggad814735047565e65d0d719fa82bef55ea83633e424adf7949ffcd87662630508c) , [fplAudioResultType_UnsetAudioBufferSize](#ggad814735047565e65d0d719fa82bef55eab87cb34a2ed37cd03c1b77cba1c3d4a6) , [fplAudioResultType_UnsuportedDeviceFormat](#ggad814735047565e65d0d719fa82bef55ea990df2494b9bfda6f945eff27b09a483) , <br> [fplAudioResultType_OutOfMemory](#ggad814735047565e65d0d719fa82bef55ea662daeeefe73ab186c3c29a9167d0778) , [fplAudioResultType_NotImplemented](#ggad814735047565e65d0d719fa82bef55ea223940100f95d65d898c32ad74dee495) , [fplAudioResultType_Failed](#ggad814735047565e65d0d719fa82bef55ea1330bfad56d91538ebc62bfb2a6eaf2c) , [fplAudioResultType_First](#ggad814735047565e65d0d719fa82bef55ea5ccdbe9202bf20778671ae9b9b94db4d) , <br> [fplAudioResultType_Last](#ggad814735047565e65d0d719fa82bef55ea585c13021fb0d223ee7c9c81785d48ad) <br> }<br>An enumeration of audio results. [More...](#gad814735047565e65d0d719fa82bef55e) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplAudioResultType](#gad814735047565e65d0d719fa82bef55e) | [fplAudioInit](#ga1d4338cd2acf0927914a44279d51a830) ([fplAudioSettings](fplAudioSettings-Struct-Reference) \*audioSettings)<br>Re/Initializes the audio system with the specified audio settings. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplAudioRelease](#ga72dd4eb3df0a0ce2a1028c75813b28c6) (void)<br>Unloads/Releases the audio system. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplAudioMode](Settings-Configurations#ga12cd2fd91607175630e7db218d0dc932) | [fplCreateAudioMode](#gad0f7296a04dc0ef70705129e1948bdb6) (const [fplAudioLatencyType](Settings-Configurations#gae308dc8b1cf8ec640392c1f87dfc1cd7) latencyType, const [fplAudioShareMode](Settings-Configurations#ga93b24df4efd61875f4f9463f8a1a4fce) shareMode)<br>Creates an audio mode from the specified audio latency type and share mode. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplDecodeAudioFormatU64](#gab4c2d4499d4e50c9c7dda07f25c96ff6) (const [fplAudioFormatU64](Settings-Configurations#ga0ef120b67d6a3cb44d5b5e4f532a3d16) format64, uint32_t \*outSampleRate, uint16_t \*outChannels, [fplAudioFormatType](Settings-Configurations#ga42197b1f5a01f861512df14fd9083589) \*outType)<br>Decodes the specified encoded audio format to the specified sample rate, channels, and type. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplAudioFormatU64](Settings-Configurations#ga0ef120b67d6a3cb44d5b5e4f532a3d16) | [fplEncodeAudioFormatU64](#ga35b671d3e6a289ac7e1507d04f4d94db) (const uint32_t sampleRate, const uint16_t channels, const [fplAudioFormatType](Settings-Configurations#ga42197b1f5a01f861512df14fd9083589) type)<br>Creates an encoded audio format from the specified sample rate, channels, and type. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplGetAudioBackendName](#ga652362ee93ebc657c9716e848a443597) (const [fplAudioBackendType](Settings-Configurations#gac41feaa9de380bc3fff766c37c62579c) backendType)<br>Gets the string that represents the given audio backend type. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplAudioBackendType](Settings-Configurations#gac41feaa9de380bc3fff766c37c62579c) | [fplGetAudioBackendType](#ga2ee3e652a100a4e3e1d21dc208b8cdbb) (void)<br>Gets the current audio backend type. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplGetAudioBufferSizeInBytes](#gade2005d6cc275d2bdf33ad9613f796c3) (const [fplAudioFormatType](Settings-Configurations#ga42197b1f5a01f861512df14fd9083589) format, const uint16_t channelCount, const uint32_t frameCount)<br>Computes the total number of bytes for the buffer and the given parameters. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplGetAudioBufferSizeInFrames](#ga794e34d88baa9bc19e438a217bf973b3) (const uint32_t sampleRate, const uint32_t bufferSizeInMilliSeconds)<br>Computes the total number of frames for a given sample rate and buffer size. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplGetAudioBufferSizeInMilliseconds](#ga7f3b9971a6cb511fbe03183f63b44910) (const uint32_t sampleRate, const uint32_t frameCount)<br>Computes the duration in milliseconds for the given sample rate and frame count. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplGetAudioChannelMap](#gac1e12ff6e2af667060455560e538dc9b) ([fplAudioChannelMap](fplAudioChannelMap-Struct-Reference) \*outMapping)<br>Gets the audio channels mapping table. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint16_t | [fplGetAudioChannelsFromLayout](#ga9a938cb777064a7daff2a26b4634e18c) (const [fplAudioChannelLayout](Settings-Configurations#gaf850039ce502362733468fea366cda55) channelLayout)<br>Returns the number of channels from the specified audio channel layout. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplGetAudioDeviceInfo](#ga3dff3b3e6305d4d70f3fc9be135b5686) (const [fplAudioDeviceID](fplAudioDeviceID-Union-Reference) \*deviceId, [fplAudioDeviceInfo](fplAudioDeviceInfo-Struct-Reference) \*outDeviceInfo)<br>Gets the audio device info for the specified audio device ID. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplGetAudioDevices](#ga22bc9f8521ddfa92b4d0827d2d10039a) (const uint32_t maxDeviceCount, const uint32_t deviceInfoSize, [fplAudioDeviceInfo](fplAudioDeviceInfo-Struct-Reference) \*outDevices)<br>Retrieves all playback audio devices. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplGetAudioFormatName](#ga289529782e3d1d763ea80aa396eb3829) (const [fplAudioFormatType](Settings-Configurations#ga42197b1f5a01f861512df14fd9083589) format)<br>Gets the string that represents the given audio format type. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplGetAudioFrameSizeInBytes](#ga475cbfc0e46a56c2e6784e2d7ffebe54) (const [fplAudioFormatType](Settings-Configurations#ga42197b1f5a01f861512df14fd9083589) format, const uint16_t channelCount)<br>Computes the number of bytes required for one interleaved audio frame - containing all the channels. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplGetAudioHardwareDevice](#ga8b13769eb589bbe0473dc3fefbcd9f2b) ([fplAudioDeviceInfo](fplAudioDeviceInfo-Struct-Reference) \*outDevice)<br>Retrieves the audio device info for the current audio device. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplGetAudioHardwareDeviceName](#ga149c86d237aa4bbcaf8dbdbf10cf2559) (void)<br>Retrieves the audio device name for the current audio device. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplGetAudioHardwareFormat](#gab642e09b9bb48ca5ca6875ab2df9deac) ([fplAudioFormat](fplAudioFormat-Struct-Reference) \*outFormat)<br>Retrieves the native audio format for the current audio device. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplAudioLatencyType](Settings-Configurations#gae308dc8b1cf8ec640392c1f87dfc1cd7) | [fplGetAudioLatencyType](#ga71212aa793c5fbe2cc9cfa2e839d7678) (const [fplAudioMode](Settings-Configurations#ga12cd2fd91607175630e7db218d0dc932) mode)<br>Gets the audio latency type from the specified audio mode. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplGetAudioSampleSizeInBytes](#ga70401cfebfae6c209496b3e418de4708) (const [fplAudioFormatType](Settings-Configurations#ga42197b1f5a01f861512df14fd9083589) format)<br>Computes the number of bytes required to write one sample with one channel. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplAudioShareMode](Settings-Configurations#ga93b24df4efd61875f4f9463f8a1a4fce) | [fplGetAudioShareMode](#gaa716baf683e9edc9ca2c54b2b62ba8af) (const [fplAudioMode](Settings-Configurations#ga12cd2fd91607175630e7db218d0dc932) mode)<br>Gets the audio share mode from the specified audio mode. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplAudioChannelLayout](Settings-Configurations#gaf850039ce502362733468fea366cda55) | [fplGetDefaultAudioChannelLayoutFromChannels](#ga088a83347acfd37cf4cf9f729bdb656a) (const uint16_t channelCount)<br>Returns the default audio channel layout from the specified channel count. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplGetTargetAudioFrameCount](#ga9b69dcd8e8ff3c9959263698877957ef) (const uint32_t inputFrameCount, const uint32_t inputSampleRate, const uint32_t outputSampleRate)<br>Computes the target number of audio frames from the specified input frame count and sample rate and the output sample rate. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplAudioResultType](#gad814735047565e65d0d719fa82bef55e) | [fplPlayAudio](#ga08f9e8ab8d25b248d68f9c70e6cb98ae) (void)<br>Start playing asynchronous audio. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplSetAudioClientReadCallback](#gaf56fde1b34be60096f36d479a437a70b) ([fpl_audio_client_read_callback](Settings-Configurations#ga28906cd41149ce74fbbffa31ab3ff2f2) \*newCallback, void \*userData)<br>Overwrites the audio client read callback. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplAudioResultType](#gad814735047565e65d0d719fa82bef55e) | [fplStopAudio](#ga1bc2b1b638290461a1099127af9023a4) (void)<br>Stop playing asynchronous audio. |

<a name="details"></a>
## Detailed Description

This category contains functions for start/stop playing audio and retrieving/changing some audio-related settings.

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="gad814735047565e65d0d719fa82bef55e"></a>
## fplAudioResultType

```c
enum fplAudioResultType
```

An enumeration of audio results.

| Name | Description |
|---|---|
| <a name="ggad814735047565e65d0d719fa82bef55ea6df9ba1df1a1ea9c1c39d434845cbe94"></a>fplAudioResultType_None | No result. |
| <a name="ggad814735047565e65d0d719fa82bef55ea73a06176737c8595b25649c3e14872e9"></a>fplAudioResultType_Success | Success. |
| <a name="ggad814735047565e65d0d719fa82bef55ea957ad6b6ce78ced4804db55b8c5a2287"></a>fplAudioResultType_InvalidArguments | Invalid arguments are passed to an audio function. |
| <a name="ggad814735047565e65d0d719fa82bef55eae5c3cb5998c1a7d4f083b48ac115afa5"></a>fplAudioResultType_SystemNotInitialized | The audio system is not initialized. |
| <a name="ggad814735047565e65d0d719fa82bef55ea558932e71300f3964803167cb9d858eb"></a>fplAudioResultType_DeviceNotInitialized | The audio device is not initialized. |
| <a name="ggad814735047565e65d0d719fa82bef55ea55a695e5e1c77ca7dd46c65dd344c0d9"></a>fplAudioResultType_DeviceAlreadyStopped | The audio device is already stopped. |
| <a name="ggad814735047565e65d0d719fa82bef55eafbed7f4d3704b6f531e8a68007de8f10"></a>fplAudioResultType_DeviceAlreadyStarted | The audio device is already started. |
| <a name="ggad814735047565e65d0d719fa82bef55ea052db176ede3f1d579c2cd75363e3dd1"></a>fplAudioResultType_DeviceBusy | The audio device is busy/waiting. |
| <a name="ggad814735047565e65d0d719fa82bef55eac438670be86b94afe3320046d54a2520"></a>fplAudioResultType_DeviceFailure | Error occurred while initializing an audio device. |
| <a name="ggad814735047565e65d0d719fa82bef55ea422dea41474fd996e662fab878f87726"></a>fplAudioResultType_NoDeviceFound | No audio device is found. |
| <a name="ggad814735047565e65d0d719fa82bef55ea3fc9b4531823e0de2371ff6f712e284e"></a>fplAudioResultType_DeviceByIdNotFound | Audio device by id was not found. |
| <a name="ggad814735047565e65d0d719fa82bef55eae63c221a1bf83edf114cbdedb84012c2"></a>fplAudioResultType_ApiFailed | Failed to load the audio API. |
| <a name="ggad814735047565e65d0d719fa82bef55ea0a0bcbecd73a50af55f74e86cd182414"></a>fplAudioResultType_PlatformNotInitialized | The platform is not initialized. |
| <a name="ggad814735047565e65d0d719fa82bef55ea4360a18f4c09ad0a445af3beaef104e7"></a>fplAudioResultType_BackendAlreadyInitialized | The audio backend is already initialized. |
| <a name="ggad814735047565e65d0d719fa82bef55ea388a14d0ccd395c083c5d7eb32df2618"></a>fplAudioResultType_NoBackendsFound | No audio backends found. |
| <a name="ggad814735047565e65d0d719fa82bef55eaca64d596ff3c811ed1630170d5ffd603"></a>fplAudioResultType_UnsetAudioFormat | The audio format type is not set. |
| <a name="ggad814735047565e65d0d719fa82bef55ea6d4cd46df7b3cec06c40e7d3b29254a3"></a>fplAudioResultType_UnsetAudioChannels | The number of audio channels is not set. |
| <a name="ggad814735047565e65d0d719fa82bef55ea83633e424adf7949ffcd87662630508c"></a>fplAudioResultType_UnsetAudioSampleRate | The sample rate is not set. |
| <a name="ggad814735047565e65d0d719fa82bef55eab87cb34a2ed37cd03c1b77cba1c3d4a6"></a>fplAudioResultType_UnsetAudioBufferSize | The audio buffer size is not set. |
| <a name="ggad814735047565e65d0d719fa82bef55ea990df2494b9bfda6f945eff27b09a483"></a>fplAudioResultType_UnsuportedDeviceFormat | The audio device format is unsupported. |
| <a name="ggad814735047565e65d0d719fa82bef55ea662daeeefe73ab186c3c29a9167d0778"></a>fplAudioResultType_OutOfMemory | No memory available. |
| <a name="ggad814735047565e65d0d719fa82bef55ea223940100f95d65d898c32ad74dee495"></a>fplAudioResultType_NotImplemented | Feature or device is not implemented. |
| <a name="ggad814735047565e65d0d719fa82bef55ea1330bfad56d91538ebc62bfb2a6eaf2c"></a>fplAudioResultType_Failed | Unknown error. |
| <a name="ggad814735047565e65d0d719fa82bef55ea5ccdbe9202bf20778671ae9b9b94db4d"></a>fplAudioResultType_First | First audio result type. |
| <a name="ggad814735047565e65d0d719fa82bef55ea585c13021fb0d223ee7c9c81785d48ad"></a>fplAudioResultType_Last | Last audio result type. |

Definition at line [12064](final-platform-layer-h#l12064) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga1d4338cd2acf0927914a44279d51a830"></a>
## fplAudioInit()

```c
fpl_common_api fplAudioResultType fplAudioInit ( fplAudioSettings * audioSettings)
```

Re/Initializes the audio system with the specified audio settings.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | audioSettings | Reference to the audio settings structure [fplAudioSettings](fplAudioSettings-Struct-Reference). |

> **Returns:** Returns the audio result type
> 
> [fplAudioResultType](#gad814735047565e65d0d719fa82bef55e)
> .

<a name="ga72dd4eb3df0a0ce2a1028c75813b28c6"></a>
## fplAudioRelease()

```c
fpl_common_api bool fplAudioRelease ( void )
```

Unloads/Releases the audio system.

> **Returns:** Returns a boolean indicating whether the audio system was unloaded or not.

<a name="gad0f7296a04dc0ef70705129e1948bdb6"></a>
## fplCreateAudioMode()

```c
fpl_common_api fplAudioMode fplCreateAudioMode ( const fplAudioLatencyType latencyType, const fplAudioShareMode shareMode )
```

Creates an audio mode from the specified audio latency type and share mode.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | latencyType | The audio latency type [fplAudioLatencyType](Settings-Configurations#gae308dc8b1cf8ec640392c1f87dfc1cd7). |
| \[in\] | shareMode | The audio share mode [fplAudioShareMode](Settings-Configurations#ga93b24df4efd61875f4f9463f8a1a4fce). |

> **Returns:** Returns the resulting audio mode
> 
> [fplAudioMode](Settings-Configurations#ga12cd2fd91607175630e7db218d0dc932)
> .

<a name="gab4c2d4499d4e50c9c7dda07f25c96ff6"></a>
## fplDecodeAudioFormatU64()

```c
fpl_common_api bool fplDecodeAudioFormatU64 ( const fplAudioFormatU64 format64, uint32_t * outSampleRate, uint16_t * outChannels, fplAudioFormatType * outType )
```

Decodes the specified encoded audio format to the specified sample rate, channels, and type.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | format64 | The encoded audio format [fplAudioFormatU64](Settings-Configurations#ga0ef120b67d6a3cb44d5b5e4f532a3d16) |
| \[out\] | outSampleRate | Reference to the output sample rate. |
| \[out\] | outChannels | Reference to the output channels. |
| \[out\] | outType | Reference to the output audio format type. |

> **Returns:** Returns a boolean indicating whether the decode was successful or not.

<a name="ga35b671d3e6a289ac7e1507d04f4d94db"></a>
## fplEncodeAudioFormatU64()

```c
fpl_common_api fplAudioFormatU64 fplEncodeAudioFormatU64 ( const uint32_t sampleRate, const uint16_t channels, const fplAudioFormatType type )
```

Creates an encoded audio format from the specified sample rate, channels, and type.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | sampleRate | The sample rate in Hz. |
| \[in\] | channels | The number of channels. |
| \[in\] | type | The audio format type. |

> **Returns:** Returns the encoded audio format
> 
> [fplAudioFormatU64](Settings-Configurations#ga0ef120b67d6a3cb44d5b5e4f532a3d16)

<a name="ga652362ee93ebc657c9716e848a443597"></a>
## fplGetAudioBackendName()

```c
fpl_common_api const char * fplGetAudioBackendName ( const fplAudioBackendType backendType)
```

Gets the string that represents the given audio backend type.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | backendType | The audio backend type [fplAudioBackendType](Settings-Configurations#gac41feaa9de380bc3fff766c37c62579c). |

> **Returns:** Returns a string for the given audio backend type.

<a name="ga2ee3e652a100a4e3e1d21dc208b8cdbb"></a>
## fplGetAudioBackendType()

```c
fpl_common_api fplAudioBackendType fplGetAudioBackendType ( void )
```

Gets the current audio backend type.

> **Returns:** Returns the current audio backend type.

<a name="gade2005d6cc275d2bdf33ad9613f796c3"></a>
## fplGetAudioBufferSizeInBytes()

```c
fpl_common_api uint32_t fplGetAudioBufferSizeInBytes ( const fplAudioFormatType format, const uint16_t channelCount, const uint32_t frameCount )
```

Computes the total number of bytes for the buffer and the given parameters.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | format | The audio format type [fplAudioFormatType](Settings-Configurations#ga42197b1f5a01f861512df14fd9083589). |
| \[in\] | channelCount | The number of channels. |
| \[in\] | frameCount | The number of frames. |

> **Returns:** Returns the total number of bytes for the buffer.

<a name="ga794e34d88baa9bc19e438a217bf973b3"></a>
## fplGetAudioBufferSizeInFrames()

```c
fpl_common_api uint32_t fplGetAudioBufferSizeInFrames ( const uint32_t sampleRate, const uint32_t bufferSizeInMilliSeconds )
```

Computes the total number of frames for a given sample rate and buffer size.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | sampleRate | The sample rate in Hz. |
| \[in\] | bufferSizeInMilliSeconds | The buffer size in milliseconds. |

> **Returns:** Returns the total number of frames for the given sample rate and buffer size.

<a name="ga7f3b9971a6cb511fbe03183f63b44910"></a>
## fplGetAudioBufferSizeInMilliseconds()

```c
fpl_common_api uint32_t fplGetAudioBufferSizeInMilliseconds ( const uint32_t sampleRate, const uint32_t frameCount )
```

Computes the duration in milliseconds for the given sample rate and frame count.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | sampleRate | The sample rate in Hz. |
| \[in\] | frameCount | The number of frames. |

> **Returns:** Returns the duration in milliseconds.

<a name="gac1e12ff6e2af667060455560e538dc9b"></a>
## fplGetAudioChannelMap()

```c
fpl_common_api bool fplGetAudioChannelMap ( fplAudioChannelMap * outMapping)
```

Gets the audio channels mapping table.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outMapping | Reference to the audio channel map structure [fplAudioChannelMap](fplAudioChannelMap-Struct-Reference). |

> **Returns:** Returns true when the channels mapping was filled out, false otherwise.

<a name="ga9a938cb777064a7daff2a26b4634e18c"></a>
## fplGetAudioChannelsFromLayout()

```c
fpl_common_api uint16_t fplGetAudioChannelsFromLayout ( const fplAudioChannelLayout channelLayout)
```

Returns the number of channels from the specified audio channel layout.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | channelLayout | The audio channel layout [fplAudioChannelLayout](Settings-Configurations#gaf850039ce502362733468fea366cda55). |

> **Returns:** Returns the number of channels.

<a name="ga3dff3b3e6305d4d70f3fc9be135b5686"></a>
## fplGetAudioDeviceInfo()

```c
fpl_common_api bool fplGetAudioDeviceInfo ( const fplAudioDeviceID * deviceId, fplAudioDeviceInfo * outDeviceInfo )
```

Gets the audio device info for the specified audio device ID.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | deviceId | The audio device ID. |
| \[out\] | outDeviceInfo | The output audio device info structure [fplAudioDeviceInfo](fplAudioDeviceInfo-Struct-Reference). |

> **Returns:** Returns a boolean indicating whether the function succeeded or not.

<a name="ga22bc9f8521ddfa92b4d0827d2d10039a"></a>
## fplGetAudioDevices()

```c
fpl_common_api uint32_t fplGetAudioDevices ( const uint32_t maxDeviceCount, const uint32_t deviceInfoSize, fplAudioDeviceInfo * outDevices )
```

Retrieves all playback audio devices.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | maxDeviceCount | The total number of devices available in the devices array. |
| \[in\] | deviceInfoSize | The size of an audio device info. |
| \[out\] | outDevices | The output array of audio device info structures [fplAudioDeviceInfo](fplAudioDeviceInfo-Struct-Reference). |

> **Returns:** Returns the number of devices found.

<a name="ga289529782e3d1d763ea80aa396eb3829"></a>
## fplGetAudioFormatName()

```c
fpl_common_api const char * fplGetAudioFormatName ( const fplAudioFormatType format)
```

Gets the string that represents the given audio format type.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | format | The audio format type [fplAudioFormatType](Settings-Configurations#ga42197b1f5a01f861512df14fd9083589). |

> **Returns:** Returns a string for the given audio format type.

<a name="ga475cbfc0e46a56c2e6784e2d7ffebe54"></a>
## fplGetAudioFrameSizeInBytes()

```c
fpl_common_api uint32_t fplGetAudioFrameSizeInBytes ( const fplAudioFormatType format, const uint16_t channelCount )
```

Computes the number of bytes required for one interleaved audio frame - containing all the channels.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | format | The audio format. |
| \[in\] | channelCount | The number of channels. |

> **Returns:** Returns the number of bytes for one frame in bytes.

<a name="ga8b13769eb589bbe0473dc3fefbcd9f2b"></a>
## fplGetAudioHardwareDevice()

```c
fpl_common_api bool fplGetAudioHardwareDevice ( fplAudioDeviceInfo * outDevice)
```

Retrieves the audio device info for the current audio device.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outDevice | Reference to the audio device info structure [fplAudioDeviceInfo](fplAudioDeviceInfo-Struct-Reference). |

> **Returns:** Returns true when an audio hardware device was active, false otherwise.

<a name="ga149c86d237aa4bbcaf8dbdbf10cf2559"></a>
## fplGetAudioHardwareDeviceName()

```c
fpl_common_api const char * fplGetAudioHardwareDeviceName ( void )
```

Retrieves the audio device name for the current audio device.

> **Returns:** Returns the name of the audio device when an audio hardware device was active, null otherwise.

<a name="gab642e09b9bb48ca5ca6875ab2df9deac"></a>
## fplGetAudioHardwareFormat()

```c
fpl_common_api bool fplGetAudioHardwareFormat ( fplAudioFormat * outFormat)
```

Retrieves the native audio format for the current audio device.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outFormat | Reference to the audio format structure [fplAudioFormat](fplAudioFormat-Struct-Reference). |

> **Returns:** Returns true when an audio hardware format was active, false otherwise.

<a name="ga71212aa793c5fbe2cc9cfa2e839d7678"></a>
## fplGetAudioLatencyType()

```c
fpl_common_api fplAudioLatencyType fplGetAudioLatencyType ( const fplAudioMode mode)
```

Gets the audio latency type from the specified audio mode.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | mode | The audio mode [fplAudioMode](Settings-Configurations#ga12cd2fd91607175630e7db218d0dc932). |

> **Returns:** Returns the matching audio latency type
> 
> [fplAudioLatencyType](Settings-Configurations#gae308dc8b1cf8ec640392c1f87dfc1cd7)
> .

<a name="ga70401cfebfae6c209496b3e418de4708"></a>
## fplGetAudioSampleSizeInBytes()

```c
fpl_common_api uint32_t fplGetAudioSampleSizeInBytes ( const fplAudioFormatType format)
```

Computes the number of bytes required to write one sample with one channel.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | format | The audio format type [fplAudioFormatType](Settings-Configurations#ga42197b1f5a01f861512df14fd9083589). |

> **Returns:** Returns the number of bytes for one sample with one channel.

<a name="gaa716baf683e9edc9ca2c54b2b62ba8af"></a>
## fplGetAudioShareMode()

```c
fpl_common_api fplAudioShareMode fplGetAudioShareMode ( const fplAudioMode mode)
```

Gets the audio share mode from the specified audio mode.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | mode | The audio mode [fplAudioMode](Settings-Configurations#ga12cd2fd91607175630e7db218d0dc932). |

> **Returns:** Returns the matching audio share mode
> 
> [fplAudioShareMode](Settings-Configurations#ga93b24df4efd61875f4f9463f8a1a4fce)
> .

<a name="ga088a83347acfd37cf4cf9f729bdb656a"></a>
## fplGetDefaultAudioChannelLayoutFromChannels()

```c
fpl_common_api fplAudioChannelLayout fplGetDefaultAudioChannelLayoutFromChannels ( const uint16_t channelCount)
```

Returns the default audio channel layout from the specified channel count.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | channelCount | The number of channels. |

> **Returns:** Returns the default audio channel layout
> 
> [fplAudioChannelLayout](Settings-Configurations#gaf850039ce502362733468fea366cda55)
> .

<a name="ga9b69dcd8e8ff3c9959263698877957ef"></a>
## fplGetTargetAudioFrameCount()

```c
fpl_common_api uint32_t fplGetTargetAudioFrameCount ( const uint32_t inputFrameCount, const uint32_t inputSampleRate, const uint32_t outputSampleRate )
```

Computes the target number of audio frames from the specified input frame count and sample rate and the output sample rate.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | inputFrameCount | The input frame count. |
| \[in\] | inputSampleRate | The input sample rate in Hz. |
| \[in\] | outputSampleRate | The output sample rate in Hz. |

> **Returns:** Returns the target number of audio frames.

<a name="ga08f9e8ab8d25b248d68f9c70e6cb98ae"></a>
## fplPlayAudio()

```c
fpl_common_api fplAudioResultType fplPlayAudio ( void )
```

Start playing asynchronous audio.

> **Returns:** Returns the audio result.

<a name="gaf56fde1b34be60096f36d479a437a70b"></a>
## fplSetAudioClientReadCallback()

```c
fpl_common_api bool fplSetAudioClientReadCallback ( fpl_audio_client_read_callback * newCallback, void * userData )
```

Overwrites the audio client read callback.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | newCallback | Reference to the audio client read callback [fpl_audio_client_read_callback](Settings-Configurations#ga28906cd41149ce74fbbffa31ab3ff2f2). |
| \[in\] | userData | Reference to the opaque client/user data. |

> **Returns:** Returns true when an audio device is ready and the callback was set, false otherwise.

> **Note:** This has no effect when audio is already playing, you have to call it when audio is in a stopped state!

<a name="ga1bc2b1b638290461a1099127af9023a4"></a>
## fplStopAudio()

```c
fpl_common_api fplAudioResultType fplStopAudio ( void )
```

Stop playing asynchronous audio.

> **Returns:** Returns the audio result.
