This category contains global settings structures/enumerations and functions to initialize/set them. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplAudioChannelMap](fplAudioChannelMap-Struct-Reference)<br>Stores the mapping of all audio channels to an audio speaker. [More...](fplAudioChannelMap-Struct-Reference#details) |
| union | [fplAudioDeviceID](fplAudioDeviceID-Union-Reference)<br>Stores the ID of the underlying backend. [More...](fplAudioDeviceID-Union-Reference#details) |
| struct | [fplAudioDeviceInfo](fplAudioDeviceInfo-Struct-Reference)<br>Stores the name and the ID of the audio device. [More...](fplAudioDeviceInfo-Struct-Reference#details) |
| struct | [fplAudioFormat](fplAudioFormat-Struct-Reference)<br>Stores audio format properties, such as type, sample rate, channels, etc. [More...](fplAudioFormat-Struct-Reference#details) |
| struct | [fplAudioSettings](fplAudioSettings-Struct-Reference)<br>Stores audio settings, such as format, device info, callbacks, backend, etc. [More...](fplAudioSettings-Struct-Reference#details) |
| union | [fplColor32](fplColor32-Union-Reference)<br>Defines a 32-bit color in format BGRA. [More...](fplColor32-Union-Reference#details) |
| struct | [fplColor32::\[struct\].components](fplColor32-struct-components-Struct-Reference) |
| struct | [fplConsoleSettings](fplConsoleSettings-Struct-Reference)<br>Stores the title and options for the console. [More...](fplConsoleSettings-Struct-Reference#details) |
| struct | [fplGamepadSettings](fplGamepadSettings-Struct-Reference)<br>Stores the settings for controlling how gamepads are handled. [More...](fplGamepadSettings-Struct-Reference#details) |
| struct | [fplGraphicsApiSettings](fplGraphicsApiSettings-Struct-Reference)<br>Stores graphics API settings. [More...](fplGraphicsApiSettings-Struct-Reference#details) |
| struct | [fplImageSource](fplImageSource-Struct-Reference)<br>Stores data for working with an image source. [More...](fplImageSource-Struct-Reference#details) |
| struct | [fplInputBackendMask](fplInputBackendMask-Struct-Reference)<br>Bitmask of enabled [fplInputBackendType](#gac79f2e90e55071ee79ac90fe8e4cf849) values. [More...](fplInputBackendMask-Struct-Reference#details) |
| struct | [fplInputSettings](fplInputSettings-Struct-Reference)<br>Stores input settings. [More...](fplInputSettings-Struct-Reference#details) |
| struct | [fplLocaleSettings](fplLocaleSettings-Struct-Reference)<br>Stores locale specific settings that may control how any string formatting is handled. [More...](fplLocaleSettings-Struct-Reference#details) |
| struct | [fplMemoryAllocationSettings](fplMemoryAllocationSettings-Struct-Reference)<br>Stores settings for memory allocation usage. [More...](fplMemoryAllocationSettings-Struct-Reference#details) |
| struct | [fplMemorySettings](fplMemorySettings-Struct-Reference)<br>Stores memory settings for dynamic and temporary allocations. [More...](fplMemorySettings-Struct-Reference#details) |
| struct | [fplOpenGLSettings](fplOpenGLSettings-Struct-Reference)<br>Stores OpenGL video settings. [More...](fplOpenGLSettings-Struct-Reference#details) |
| struct | [fplOpenGLVersion](fplOpenGLVersion-Struct-Reference)<br>Stores an OpenGL version together with its profile, an entry of [fplOpenGLSettings::fallbackVersions](fplOpenGLSettings-Struct-Reference#a36862e72e7c618c8114c948ba87fe010). [More...](fplOpenGLVersion-Struct-Reference#details) |
| struct | [fplSettings](fplSettings-Struct-Reference)<br>Stores settings, such as window, video, etc. [More...](fplSettings-Struct-Reference#details) |
| union | [fplSpecificAudioSettings](fplSpecificAudioSettings-Union-Reference)<br>Stores backend-specific audio settings. [More...](fplSpecificAudioSettings-Union-Reference#details) |
| struct | [fplVideoSettings](fplVideoSettings-Struct-Reference)<br>Stores video settings such as backend, v-sync, API-settings, etc. [More...](fplVideoSettings-Struct-Reference#details) |
| struct | [fplVulkanSettings](fplVulkanSettings-Struct-Reference)<br>Stores Vulkan video settings. [More...](fplVulkanSettings-Struct-Reference#details) |
| struct | [fplWindowCallbacks](fplWindowCallbacks-Struct-Reference)<br>Stores the window callbacks. [More...](fplWindowCallbacks-Struct-Reference#details) |
| struct | [fplWindowHandle](fplWindowHandle-Struct-Reference)<br>The opaque handle of a window, used by the Multi variants of the window functions (e.g. [More...](fplWindowHandle-Struct-Reference#details) |
| struct | [fplWindowPosition](fplWindowPosition-Struct-Reference)<br>Stores the position of a window. [More...](fplWindowPosition-Struct-Reference#details) |
| struct | [fplWindowSettings](fplWindowSettings-Struct-Reference)<br>Stores window settings, such as size, title, etc. [More...](fplWindowSettings-Struct-Reference#details) |
| struct | [fplWindowSize](fplWindowSize-Struct-Reference)<br>Stores the size of a window. [More...](fplWindowSize-Struct-Reference#details) |

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [FPL_GAMEPAD_MAPPING_RESOLVE_CALLBACK](#ga57e032503be4e0139411008079f6a0bc)(name)<br>Defines a prototype for a gamepad mapping resolver function. |
| #define | [FPL_MAX_AUDIO_CHANNEL_COUNT](#gaa9486f3a7b552b951cac63c24d32f928)<br>Maximum number of audio channels. |
| #define | [FPL_MAX_INPUT_BACKEND_COUNT](#ga38b67e2ada9333c4fe0b813e99c5736f)<br>Maximum number of input backends that can be active at once. |
| #define | [FPL_MAX_OPENGL_FALLBACK_VERSION_COUNT](#gaf4cb90328d76d2d74de52f92eed8cae3)<br>OpenGLContextFlags operator overloads for C++. |

### <a name="typedef-members"></a> Typedefs

| Type | Name |
|---|---|
| typedef uint32_t | [fpl_audio_client_read_callback](#ga28906cd41149ce74fbbffa31ab3ff2f2)(const [fplAudioFormat](fplAudioFormat-Struct-Reference) \*deviceFormat, const uint32_t frameCount, void \*outputSamples, void \*userData)<br>A function definition for a callback that is called to read audio samples from the client. |
| typedef bool | [fpl_gamepad_mapping_resolver_callback](#ga48f84bbce02ab3aa1e3f9d9a6a8db571)(const [fplGamepadInfo](fplGamepadInfo-Struct-Reference) \*info, [fplGamepadMapping](fplGamepadMapping-Struct-Reference) \*outMapping, void \*userData)<br>Optional callback invoked once per controller connect on raw-HID gamepad backends (DirectInput, Linux joystick/evdev, etc.) to install a custom [fplGamepadMapping](fplGamepadMapping-Struct-Reference) for the device. |
| typedef void \* | [fpl_memory_allocate_callback](#ga96104e051a5b0214b64104163dcf5894)(void \*userData, const size_t size, const size_t alignment)<br>A function definition for a custom memory allocation callback. |
| typedef void | [fpl_memory_release_callback](#ga517f19ef3e432b7e2b7758c77548053d)(void \*userData, void \*ptr)<br>A function definition for a custom memory release callback. |
| typedef bool | [fpl_window_event_callback](#ga6dd4b37ffd052f5dd932294b74f7271f)(const [fplPlatformType](#gacd1fb91ca6bc11081b1694e14cae9b04) platformType, void \*windowState, void \*rawEventData, void \*userData)<br>A function definition for a callback executed for each raw window event. |
| typedef [fpl_window_event_callback](#ga6dd4b37ffd052f5dd932294b74f7271f) | [fpl_window_exposed_callback](#ga73956e87bf84101af6641038448ab53a)<br>A function definition for a callback executed when the window needs to be exposed/repainted. |
| typedef uint64_t | [fplAudioFormatU64](#ga0ef120b67d6a3cb44d5b5e4f532a3d16)<br>Encoded audio format in 64-bit (\[63\] Unused 8-bit, Type 8-bit, Channels 16-bit, Sample rate 32-bit \[0\]). |
| typedef void | [fplVulkanValidationLayerCallback](#gaaaff3c004b73d132c266955770b191a2)(void \*userData, const char \*message, const uint32_t messageSeverity, const uint32_t messageType, const void \*debugUtilsMessengerCallbackData)<br>A function definition for the debug callback that is called, when the validation layer writes something. |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplAudioBackendType](#gac41feaa9de380bc3fff766c37c62579c) { <br> [fplAudioBackendType_None](#ggac41feaa9de380bc3fff766c37c62579ca905e0bf0d893490a7a27be82320f9226) , [fplAudioBackendType_Auto](#ggac41feaa9de380bc3fff766c37c62579caaac3c0b2fa5aa8562e9c92bad3c42bea) , [fplAudioBackendType_DirectSound](#ggac41feaa9de380bc3fff766c37c62579cace8b2895002005c692ca71e20b025642) , [fplAudioBackendType_WASAPI](#ggac41feaa9de380bc3fff766c37c62579ca43d59aa707aec88b50a63077337b0bf4) , <br> [fplAudioBackendType_Alsa](#ggac41feaa9de380bc3fff766c37c62579ca5ff65282709902df87cb930e62c955b0) , [fplAudioBackendType_PulseAudio](#ggac41feaa9de380bc3fff766c37c62579cab70b9171b911e8a1ea894bc4ee3f452b) , [fplAudioBackendType_PipeWire](#ggac41feaa9de380bc3fff766c37c62579ca9e3c3638ac4324e544e920f144908a9b) , [fplAudioBackendType_OSS](#ggac41feaa9de380bc3fff766c37c62579cab7604556aa3d7352cf5dd505857da8d4) , <br> [fplAudioBackendType_First](#ggac41feaa9de380bc3fff766c37c62579ca49eed2d9a0fb2ab48f2ef8d773cb80b1) , [fplAudioBackendType_Last](#ggac41feaa9de380bc3fff766c37c62579ca54aceea84988d866c846d4bd8a25cccd) <br> }<br>An enumeration of audio backend types. [More...](#gac41feaa9de380bc3fff766c37c62579c) |
| enum | [fplAudioChannelLayout](#gaf850039ce502362733468fea366cda55) { <br> [fplAudioChannelLayout_Unsupported](#ggaf850039ce502362733468fea366cda55acac7a1d2b3744c58a58878cbc9184119) , [fplAudioChannelLayout_Automatic](#ggaf850039ce502362733468fea366cda55a384da5e0ba0863039874573f537869e0) , [fplAudioChannelLayout_Mono](#ggaf850039ce502362733468fea366cda55ae44af13773ac15c4500c199ffe13c586) , [fplAudioChannelLayout_Stereo](#ggaf850039ce502362733468fea366cda55a9d2ace0906c630ddea031217ee024542) , <br> [fplAudioChannelLayout_2_1](#ggaf850039ce502362733468fea366cda55a60fcf472127761641bb9571bbfdfffde) , [fplAudioChannelLayout_3_0_Surround](#ggaf850039ce502362733468fea366cda55ad0c245728f7adf948fbcce0f334e6244) , [fplAudioChannelLayout_4_0_Quad](#ggaf850039ce502362733468fea366cda55a8616cf35f43cae90874270ca5de5d666) , [fplAudioChannelLayout_4_0_Surround](#ggaf850039ce502362733468fea366cda55a31f2bab4c4a968bdb6196df6f198515c) , <br> [fplAudioChannelLayout_4_1](#ggaf850039ce502362733468fea366cda55a1cfdb8c81fe2ef38415dc50b452f760e) , [fplAudioChannelLayout_5_0_Surround](#ggaf850039ce502362733468fea366cda55a9dfdaf0a7800b4b55ef46f82f659f9d2) , [fplAudioChannelLayout_5_1](#ggaf850039ce502362733468fea366cda55abb5c8787333e6b894e607d40254a9e5d) , [fplAudioChannelLayout_6_1](#ggaf850039ce502362733468fea366cda55ab00ff549f528a2f3f419e5daffdece5b) , <br> [fplAudioChannelLayout_7_1](#ggaf850039ce502362733468fea366cda55ab4815f06ef6de85b5639a4f960f683b6) , [fplAudioChannelLayout_First](#ggaf850039ce502362733468fea366cda55a87dbd6cd06cadd0b0e925284dfdc3066) , [fplAudioChannelLayout_Last](#ggaf850039ce502362733468fea366cda55a43912d5509644196a367afeb9816cbd6) <br> }<br>An enumeration of audio channel layouts. [More...](#gaf850039ce502362733468fea366cda55) |
| enum | [fplAudioChannelType](#gac3aeb4837a20dbe686852ec9d2aeddc1) { <br> [fplAudioChannelType_None](#ggac3aeb4837a20dbe686852ec9d2aeddc1ad2e8fb82cd9f288fb4d17fca19b927f2) , [fplAudioChannelType_FrontLeft](#ggac3aeb4837a20dbe686852ec9d2aeddc1a17b58a1cd003f506f815a27853e6c1ce) , [fplAudioChannelType_FrontRight](#ggac3aeb4837a20dbe686852ec9d2aeddc1a66fb1f77ff16cb644dac3656c23d4f6c) , [fplAudioChannelType_FrontCenter](#ggac3aeb4837a20dbe686852ec9d2aeddc1ac6a2ba136add156643863443024b40b3) , <br> [fplAudioChannelType_LowFrequency](#ggac3aeb4837a20dbe686852ec9d2aeddc1a8d9fe21893b4bdc3574be59f679df53f) , [fplAudioChannelType_BackLeft](#ggac3aeb4837a20dbe686852ec9d2aeddc1a3e1c1d164abb482786c7d5ebc2657bbd) , [fplAudioChannelType_BackRight](#ggac3aeb4837a20dbe686852ec9d2aeddc1abea044b75ef6b0c86fb0278e3c83b068) , [fplAudioChannelType_FrontLeftOfCenter](#ggac3aeb4837a20dbe686852ec9d2aeddc1a131c383ad6cbb89360344560aed54e09) , <br> [fplAudioChannelType_FrontRightOfCenter](#ggac3aeb4837a20dbe686852ec9d2aeddc1a19026e2485bb8a625e378ce37d305880) , [fplAudioChannelType_BackCenter](#ggac3aeb4837a20dbe686852ec9d2aeddc1ada6b43f3375cb3018841d3fd6e13bf18) , [fplAudioChannelType_SideLeft](#ggac3aeb4837a20dbe686852ec9d2aeddc1a198b2604d4783d212244942e89a9c80f) , [fplAudioChannelType_SideRight](#ggac3aeb4837a20dbe686852ec9d2aeddc1a5227d834036f335dbf60bbcc62bbb866) , <br> [fplAudioChannelType_TopCenter](#ggac3aeb4837a20dbe686852ec9d2aeddc1a3f114059e3c2098e80e7bb7fb194b6ac) , [fplAudioChannelType_TopFrontLeft](#ggac3aeb4837a20dbe686852ec9d2aeddc1a9f66a9d144c97ac855836d07b24bc3af) , [fplAudioChannelType_TopFrontCenter](#ggac3aeb4837a20dbe686852ec9d2aeddc1ab37471749af41254808ba392d7a428a8) , [fplAudioChannelType_TopFrontRight](#ggac3aeb4837a20dbe686852ec9d2aeddc1abbced4925b969380b31ec13d6a745925) , <br> [fplAudioChannelType_TopBackLeft](#ggac3aeb4837a20dbe686852ec9d2aeddc1adb2573fcc40b99f92ee07fa178d4c8c0) , [fplAudioChannelType_TopBackCenter](#ggac3aeb4837a20dbe686852ec9d2aeddc1a1f86d8b0f4ecc75a3ba1dcc69475677c) , [fplAudioChannelType_TopBackRight](#ggac3aeb4837a20dbe686852ec9d2aeddc1a214c39500cf092074475abb6403d30c2) , [fplAudioChannelType_AUX0](#ggac3aeb4837a20dbe686852ec9d2aeddc1ad3e5c9d6e99f72f3fb099435840c6c07) , <br> [fplAudioChannelType_AUX1](#ggac3aeb4837a20dbe686852ec9d2aeddc1a585f8cd2a3a7ad78333123dd36e7df69) , [fplAudioChannelType_AUX2](#ggac3aeb4837a20dbe686852ec9d2aeddc1af03ce6147895f888768952f500ca21b5) , [fplAudioChannelType_AUX3](#ggac3aeb4837a20dbe686852ec9d2aeddc1ac3b3cbe67978e17b096cf7b1eedf24ca) , [fplAudioChannelType_AUX4](#ggac3aeb4837a20dbe686852ec9d2aeddc1af4ef83ef140ff753343e4a7fe0aca47c) , <br> [fplAudioChannelType_AUX5](#ggac3aeb4837a20dbe686852ec9d2aeddc1a432ab74e553dff540c425fcf5bbe3096) , [fplAudioChannelType_AUX6](#ggac3aeb4837a20dbe686852ec9d2aeddc1a1591d764065813b4a205ff654dfdac50) , [fplAudioChannelType_AUX7](#ggac3aeb4837a20dbe686852ec9d2aeddc1ad85e564948f26577ce147eb927ab9ee8) , [fplAudioChannelType_AUX8](#ggac3aeb4837a20dbe686852ec9d2aeddc1a04e3c5d8534985ba7862985680a61a00) , <br> [fplAudioChannelType_AUX9](#ggac3aeb4837a20dbe686852ec9d2aeddc1a38be4fc97bc2eb3576f6fe7df65325ac) , [fplAudioChannelType_AUX10](#ggac3aeb4837a20dbe686852ec9d2aeddc1a5bf2bcf93204cb103173f274053006d5) , [fplAudioChannelType_AUX11](#ggac3aeb4837a20dbe686852ec9d2aeddc1a723478b2559508f62fb2a4f85eff8d81) , [fplAudioChannelType_AUX12](#ggac3aeb4837a20dbe686852ec9d2aeddc1a2a0144fdfaa7fb653c297c59a3d2229c) , <br> [fplAudioChannelType_AUX13](#ggac3aeb4837a20dbe686852ec9d2aeddc1a046560a1e6904c24be43e0fd5b88336b) , [fplAudioChannelType_AUX14](#ggac3aeb4837a20dbe686852ec9d2aeddc1aa6285cb0cf6c664f4c909ed462bb05da) , [fplAudioChannelType_AUX15](#ggac3aeb4837a20dbe686852ec9d2aeddc1ad2e2c6e18e35fea2365e4278e71fac7f) , [fplAudioChannelType_First](#ggac3aeb4837a20dbe686852ec9d2aeddc1a881cf41b5086716906dbcc0937ec557a) , <br> [fplAudioChannelType_Last](#ggac3aeb4837a20dbe686852ec9d2aeddc1ab8f78792d3403e0751c983ce89421b69) <br> }<br>An enumeration of audio channel types. [More...](#gac3aeb4837a20dbe686852ec9d2aeddc1) |
| enum | [fplAudioDefaultFields](#gaba6abc83520fe2b1e3f7ddeca898d99a) { <br> [fplAudioDefaultFields_None](#ggaba6abc83520fe2b1e3f7ddeca898d99aaab6afbcdae557d825a9a057f8404886f) , [fplAudioDefaultFields_BufferSize](#ggaba6abc83520fe2b1e3f7ddeca898d99aaf06eaae2977e8634711477dcda878393) , [fplAudioDefaultFields_SampleRate](#ggaba6abc83520fe2b1e3f7ddeca898d99aa3f8baf7a3b34d9582252f645122f215d) , [fplAudioDefaultFields_Channels](#ggaba6abc83520fe2b1e3f7ddeca898d99aa00a547b14f9742d97b24453cbc222ba4) , <br> [fplAudioDefaultFields_Periods](#ggaba6abc83520fe2b1e3f7ddeca898d99aa09b834945fecb53ae27a9c8b6234a7a6) , [fplAudioDefaultFields_Type](#ggaba6abc83520fe2b1e3f7ddeca898d99aa5d6efdbc6ca42838bb3d499c1ca399c9) , [fplAudioDefaultFields_ChannelLayout](#ggaba6abc83520fe2b1e3f7ddeca898d99aa3bcca0b9c8d96d55d266388eb6fd60e5) <br> }<br>An enumeration of audio default fields. [More...](#gaba6abc83520fe2b1e3f7ddeca898d99a) |
| enum | [fplAudioFormatType](#ga42197b1f5a01f861512df14fd9083589) { <br> [fplAudioFormatType_None](#gga42197b1f5a01f861512df14fd9083589aa28f38badb487d30b3750a3f14e3ba97) , [fplAudioFormatType_U8](#gga42197b1f5a01f861512df14fd9083589a18ac4011ef55a0b20ccf05106f16ed71) , [fplAudioFormatType_S16](#gga42197b1f5a01f861512df14fd9083589a920c1db837155c92578088142bd60446) , [fplAudioFormatType_S24](#gga42197b1f5a01f861512df14fd9083589a86903fe2bc5f154664950c3ea988eb30) , <br> [fplAudioFormatType_S32](#gga42197b1f5a01f861512df14fd9083589aa94f4da3254d4b5d5ad11c8439282da3) , [fplAudioFormatType_S64](#gga42197b1f5a01f861512df14fd9083589acf65bc8923c5871f626b8da576000469) , [fplAudioFormatType_F32](#gga42197b1f5a01f861512df14fd9083589ac4b9862527547fa85cf436ce2ac78a16) , [fplAudioFormatType_F64](#gga42197b1f5a01f861512df14fd9083589a3137acec676407bf3a6bec9c42a3137c) , <br> [fplAudioFormatType_First](#gga42197b1f5a01f861512df14fd9083589ae0d2a580a84614138d3ecc36b8887fb2) , [fplAudioFormatType_Last](#gga42197b1f5a01f861512df14fd9083589a8d5b606d7d83b5537271c1b964bc1f27) <br> }<br>An enumeration of audio format types. [More...](#ga42197b1f5a01f861512df14fd9083589) |
| enum | [fplAudioLatencyType](#gae308dc8b1cf8ec640392c1f87dfc1cd7) { [fplAudioLatencyType_Conservative](#ggae308dc8b1cf8ec640392c1f87dfc1cd7ae9f6360f8505f643de46603e4f3739c0) , [fplAudioLatencyType_Low](#ggae308dc8b1cf8ec640392c1f87dfc1cd7a9c6a42bfac77debbbfef418641e1119a) }<br>[fplAudioDefaultFields](#gaba6abc83520fe2b1e3f7ddeca898d99a) operator overloads for C++. [More...](#gae308dc8b1cf8ec640392c1f87dfc1cd7) |
| enum | [fplAudioMode](#ga12cd2fd91607175630e7db218d0dc932) { [fplAudioMode_Shared_Conservative](#gga12cd2fd91607175630e7db218d0dc932acb669edca3598bfa98714dc7304e6817) , [fplAudioMode_Exclusive_Conservative](#gga12cd2fd91607175630e7db218d0dc932a64a10f381227ed71d64f8f53cd5cff34) , [fplAudioMode_Shared_LowLatency](#gga12cd2fd91607175630e7db218d0dc932aa5b32364ca808344720e05df134adabe) , [fplAudioMode_Exclusive_LowLatency](#gga12cd2fd91607175630e7db218d0dc932a4628b6b7da070550af89ccb8b9f5d49d) }<br>An enumeration of audio modes that combines conservative/latency and exclusive/shared. [More...](#ga12cd2fd91607175630e7db218d0dc932) |
| enum | [fplAudioShareMode](#ga93b24df4efd61875f4f9463f8a1a4fce) { [fplAudioShareMode_Shared](#gga93b24df4efd61875f4f9463f8a1a4fceac9f56e73af7ef146bf2d951f1d9346c7) , [fplAudioShareMode_Exclusive](#gga93b24df4efd61875f4f9463f8a1a4fcea2de49295cb994a6e3e8f3505b2852612) }<br>An enumeration of audio share modes. [More...](#ga93b24df4efd61875f4f9463f8a1a4fce) |
| enum | [fplImageType](#ga1322a27de1d2b151a61b95e1c82e27dc) { [fplImageType_None](#gga1322a27de1d2b151a61b95e1c82e27dca0a3ccc92c4d950a81912eec355bf1167) , [fplImageType_RGBA](#gga1322a27de1d2b151a61b95e1c82e27dcad88b259573f152a89fba2d5e0c37eeb5) }<br>An enumeration of image types. [More...](#ga1322a27de1d2b151a61b95e1c82e27dc) |
| enum | [fplInitFlags](#ga293c13e9c1e86f845da8815f01cc254d) { <br> [fplInitFlags_None](#gga293c13e9c1e86f845da8815f01cc254da069aa4daf9c64655d47716e0d9e5b3c3) , [fplInitFlags_Console](#gga293c13e9c1e86f845da8815f01cc254daba969105be04aa6549994893bc6a9deb) , [fplInitFlags_Window](#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b) , [fplInitFlags_Video](#gga293c13e9c1e86f845da8815f01cc254daa2f4e11552d64bfa87c5590d6594b5d4) , <br> [fplInitFlags_Audio](#gga293c13e9c1e86f845da8815f01cc254da101d3d98948fd70f2ed649f1654afda8) , [fplInitFlags_Gamepad](#gga293c13e9c1e86f845da8815f01cc254da30df3e6c2015ed3459778de61a5deab9) , [fplInitFlags_Keyboard](#gga293c13e9c1e86f845da8815f01cc254da2784b83459ea048b61ab9677563fc367) , [fplInitFlags_Mouse](#gga293c13e9c1e86f845da8815f01cc254da112aba4a33d19255a236b8d069935f7e) , <br> [fplInitFlags_Network](#gga293c13e9c1e86f845da8815f01cc254daf5d018cc23ab7e332965395105ef7b9f) , [fplInitFlags_Input](#gga293c13e9c1e86f845da8815f01cc254daaf7a0dcd15148cf792c916a53f59bdb6) , [fplInitFlags_All](#gga293c13e9c1e86f845da8815f01cc254da1efcac3983d042db1f6266af67535a71) <br> }<br>An enumeration of initialization flags. [More...](#ga293c13e9c1e86f845da8815f01cc254d) |
| enum | [fplInputBackendType](#gac79f2e90e55071ee79ac90fe8e4cf849) { <br> [fplInputBackendType_None](#ggac79f2e90e55071ee79ac90fe8e4cf849a8be0d5dc8b8ef4d1aa5baa3d22696de6) , [fplInputBackendType_Auto](#ggac79f2e90e55071ee79ac90fe8e4cf849a2d434c9e25a4701cddcaf957e00f7c04) , [fplInputBackendType_XInput](#ggac79f2e90e55071ee79ac90fe8e4cf849ae85bcb386889ff9f46841b68260f6851) , [fplInputBackendType_DInput](#ggac79f2e90e55071ee79ac90fe8e4cf849a22b6bfcd258d43db553e9877e8eebece) , <br> [fplInputBackendType_LinuxJoystick](#ggac79f2e90e55071ee79ac90fe8e4cf849a0821b13813f176da4540cf39454cd643) , [fplInputBackendType_X11Kbm](#ggac79f2e90e55071ee79ac90fe8e4cf849a5bbcf61fec6fec41b9abb7259fb64c93) , [fplInputBackendType_Win32](#ggac79f2e90e55071ee79ac90fe8e4cf849a93b0957f41d99effdf70d1e47b249616) , [fplInputBackendType_First](#ggac79f2e90e55071ee79ac90fe8e4cf849a87edf0b6df0c215df41e8f0901e9d613) , <br> [fplInputBackendType_Last](#ggac79f2e90e55071ee79ac90fe8e4cf849ac18b543a52a66ad105ad13fe4220ecb5) <br> }<br>InputSourceType operator overloads for C++. [More...](#gac79f2e90e55071ee79ac90fe8e4cf849) |
| enum | [fplInputSourceType](#ga21669fd84cb010b7a08385106ca6d2d0) { <br> [fplInputSourceType_None](#gga21669fd84cb010b7a08385106ca6d2d0ae3c156e9948451ed3994e92e984fac7c) , [fplInputSourceType_Keyboard](#gga21669fd84cb010b7a08385106ca6d2d0a5183927096ec1552ed3e2822fccd1db2) , [fplInputSourceType_Mouse](#gga21669fd84cb010b7a08385106ca6d2d0a5e866a7e90511bb9cef59b023b9cd96e) , [fplInputSourceType_Gamepad](#gga21669fd84cb010b7a08385106ca6d2d0a634c5851d67be95635e98193f1688e93) , <br> [fplInputSourceType_All](#gga21669fd84cb010b7a08385106ca6d2d0a9bde35ac6d49787030bcac0ef584766e) <br> }<br>A bitmask of input source kinds (keyboard, mouse, gamepad). [More...](#ga21669fd84cb010b7a08385106ca6d2d0) |
| enum | [fplMemoryAllocationMode](#ga66afd44b120695731984f654a77d38b8) { [fplMemoryAllocationMode_Automatic](#gga66afd44b120695731984f654a77d38b8aef11e909f6e1ea7ddd99a9e6e31d216a) , [fplMemoryAllocationMode_Custom](#gga66afd44b120695731984f654a77d38b8ad71254571d0fabf9f618789874a5e10f) }<br>An enumeration of dynamic memory allocation modes. [More...](#ga66afd44b120695731984f654a77d38b8) |
| enum | [fplOpenGLCompatibilityFlags](#ga72169556d1dcb4c1c13928344c65ea38) { [fplOpenGLCompatibilityFlags_Legacy](#gga72169556d1dcb4c1c13928344c65ea38a99c4e6912d263e213cb1b98c88fef625) , [fplOpenGLCompatibilityFlags_Core](#gga72169556d1dcb4c1c13928344c65ea38a9fec95849289b0a1a4df9e5b6e5f8fb5) , [fplOpenGLCompatibilityFlags_Compatibility](#gga72169556d1dcb4c1c13928344c65ea38adf4f820b23f39ba792f72dd5f3f04a7e) , [fplOpenGLCompatibilityFlags_Forward](#gga72169556d1dcb4c1c13928344c65ea38ad2e94c64a95160ca8cefe9785f3b973f) }<br>An enumeration of OpenGL compatibility flags. [More...](#ga72169556d1dcb4c1c13928344c65ea38) |
| enum | [fplOpenGLContextFlags](#ga70a1ac20c4e2553f8861f84626201595) { [fplOpenGLContextFlags_None](#gga70a1ac20c4e2553f8861f84626201595a7b296a6a6032dfcf39ed8a0e7f24330d) , [fplOpenGLContextFlags_Debug](#gga70a1ac20c4e2553f8861f84626201595a61c177d72c168c92c441e71553ad08f1) , [fplOpenGLContextFlags_NoError](#gga70a1ac20c4e2553f8861f84626201595a75bd76f6e31f77a3293dc0a4866ab2a2) }<br>An enumeration of OpenGL context flags, requested for a modern context in addition to its profile. [More...](#ga70a1ac20c4e2553f8861f84626201595) |
| enum | [fplPlatformResultType](#ga2d62d27b8eee7115fa748e8776e1b32b) { <br> [fplPlatformResultType_FailedNetwork](#gga2d62d27b8eee7115fa748e8776e1b32bacf70048909701e3d2b2f4731c16c42fb) , [fplPlatformResultType_FailedWindow](#gga2d62d27b8eee7115fa748e8776e1b32ba20032a1d1424d158e8907889d7b0b32b) , [fplPlatformResultType_FailedAudio](#gga2d62d27b8eee7115fa748e8776e1b32ba3fc99b068299fee9024539d3e6ad581f) , [fplPlatformResultType_FailedVideo](#gga2d62d27b8eee7115fa748e8776e1b32ba9f6c6532eaf2c5147b8965afb5848852) , <br> [fplPlatformResultType_FailedPlatform](#gga2d62d27b8eee7115fa748e8776e1b32ba0ded268b2d1b34465c1ea0ced1cbdb5a) , [fplPlatformResultType_OutOfMemory](#gga2d62d27b8eee7115fa748e8776e1b32ba31df44831cf86ed759c3c2d1593ae770) , [fplPlatformResultType_AlreadyInitialized](#gga2d62d27b8eee7115fa748e8776e1b32ba7fbf647e0c9754784ee92f4c8897cec2) , [fplPlatformResultType_NotInitialized](#gga2d62d27b8eee7115fa748e8776e1b32baa1fb2febf7dc9846100187c051236acf) , <br> [fplPlatformResultType_Success](#gga2d62d27b8eee7115fa748e8776e1b32ba3b9561ff208750be58acf342200d4ccf) , [fplPlatformResultType_First](#gga2d62d27b8eee7115fa748e8776e1b32ba4cb72e253ca64061571069fa4f245b24) , [fplPlatformResultType_Last](#gga2d62d27b8eee7115fa748e8776e1b32ba1e710c361f9b8af2a527f3c381ce567e) <br> }<br>An enumeration of platform result types. [More...](#ga2d62d27b8eee7115fa748e8776e1b32b) |
| enum | [fplPlatformType](#gacd1fb91ca6bc11081b1694e14cae9b04) { <br> [fplPlatformType_Unknown](#ggacd1fb91ca6bc11081b1694e14cae9b04aaff785090f8e5feda07cb6fdb3590204) , [fplPlatformType_Windows](#ggacd1fb91ca6bc11081b1694e14cae9b04ac10420c812af62d7b1f2c5f05ba6c837) , [fplPlatformType_Linux](#ggacd1fb91ca6bc11081b1694e14cae9b04a45a66184610209d23e8e65cee17472e6) , [fplPlatformType_Unix](#ggacd1fb91ca6bc11081b1694e14cae9b04af26907e38eedfa640842606e1737be8e) , <br> [fplPlatformType_First](#ggacd1fb91ca6bc11081b1694e14cae9b04aed65968478dadabffef74ecdfd7bd3d5) , [fplPlatformType_Last](#ggacd1fb91ca6bc11081b1694e14cae9b04ab0a70430e52a329722b07163dd986c79) <br> }<br>InitFlags operator overloads for C++. [More...](#gacd1fb91ca6bc11081b1694e14cae9b04) |
| enum | [fplVideoBackendType](#gacb041e380f4f8521a249aa9f4ef3e927) { <br> [fplVideoBackendType_None](#ggacb041e380f4f8521a249aa9f4ef3e927a65d3333eebe9a9ba55e6aebe36a64ad2) , [fplVideoBackendType_Software](#ggacb041e380f4f8521a249aa9f4ef3e927a6eb5fc6f67cb475eb3c40537cf19aa52) , [fplVideoBackendType_OpenGL](#ggacb041e380f4f8521a249aa9f4ef3e927adb4fe5ea9855956cf23d64912da1caef) , [fplVideoBackendType_Vulkan](#ggacb041e380f4f8521a249aa9f4ef3e927a2b3e5792b36f36fc0c9e10f71586664f) , <br> [fplVideoBackendType_First](#ggacb041e380f4f8521a249aa9f4ef3e927ac3ccaed34e3a63dbcb63ce25ad00e9e4) , [fplVideoBackendType_Last](#ggacb041e380f4f8521a249aa9f4ef3e927ae1bc035e665db43728d682c256b9a498) <br> }<br>An enumeration of video backend types. [More...](#gacb041e380f4f8521a249aa9f4ef3e927) |
| enum | [fplVulkanValidationLayerMode](#ga412ee2e3f118841596a96a64199b37dc) { [fplVulkanValidationLayerMode_Disabled](#gga412ee2e3f118841596a96a64199b37dcaacfa1e44bace2a9f5150dead22ccb6c7) , [fplVulkanValidationLayerMode_Optional](#gga412ee2e3f118841596a96a64199b37dcaf06b314e5c3a31ad7d70e4078419dd32) , [fplVulkanValidationLayerMode_Required](#gga412ee2e3f118841596a96a64199b37dca954c337c53f067c97d4eece2fe009838) }<br>An enumeration of Vulkan validation layer modes. [More...](#ga412ee2e3f118841596a96a64199b37dc) |
| enum | [fplVulkanValidationSeverity](#gaf9255114ec4223d135b4f90963d89410) { <br> [fplVulkanValidationSeverity_Off](#ggaf9255114ec4223d135b4f90963d89410a1e60247b8e23b421d4a10ea3dacd2d7b) , [fplVulkanValidationSeverity_Error](#ggaf9255114ec4223d135b4f90963d89410a893f063ccda1671928fa1da0b6aa5800) , [fplVulkanValidationSeverity_Warning](#ggaf9255114ec4223d135b4f90963d89410ad6999126b7347a4327bb1d2dbe4675a6) , [fplVulkanValidationSeverity_Info](#ggaf9255114ec4223d135b4f90963d89410a847812ba795fcdb320e38e0c6f4662a7) , <br> [fplVulkanValidationSeverity_Verbose](#ggaf9255114ec4223d135b4f90963d89410a0f06ca8215c1d50c576b04848e4231a9) , [fplVulkanValidationSeverity_All](#ggaf9255114ec4223d135b4f90963d89410a1e99b201e3ed763f9e63c2a9e0d376bb) <br> }<br>An enumeration of Vulkan validation layer logging severity. [More...](#gaf9255114ec4223d135b4f90963d89410) |
| enum | [fplWindowState](#ga56b305a3a99364bd850709a443303ab5) { <br> [fplWindowState_Unknown](#gga56b305a3a99364bd850709a443303ab5a2d8524e4841abbde5f95d001e4840c2e) , [fplWindowState_Normal](#gga56b305a3a99364bd850709a443303ab5a89908396b191dec639b377f5d6fcaa31) , [fplWindowState_Iconify](#gga56b305a3a99364bd850709a443303ab5ad272fafc3da69ec51ae01122105d7936) , [fplWindowState_Maximize](#gga56b305a3a99364bd850709a443303ab5ac1173899ca4eef051c6d9b7779e28599) , <br> [fplWindowState_Fullscreen](#gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48) <br> }<br>An enumeration containing the states of a window. [More...](#ga56b305a3a99364bd850709a443303ab5) |
| enum | [fplWindowVisibilityState](#gaf32d466296dea395f5822d43c732ec43) { [fplWindowVisibilityState_Unknown](#ggaf32d466296dea395f5822d43c732ec43a35a2880f24d1996e781a593951a63b60) , [fplWindowVisibilityState_Show](#ggaf32d466296dea395f5822d43c732ec43a76f341e39d8ed90513a613e5b750e7de) , [fplWindowVisibilityState_Hide](#ggaf32d466296dea395f5822d43c732ec43ae0e323992cfe6d93817cd1df9c42e7e4) }<br>An enumeration containing the visibility state of a window. [More...](#gaf32d466296dea395f5822d43c732ec43) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplColor32](fplColor32-Union-Reference) | [fplCreateColorRGBA](#ga97d29d8149d5de8021ee2f0a8e3b5681) (const uint8_t r, const uint8_t g, const uint8_t b, const uint8_t a)<br>Creates a 32-bit color structure from the specified R, G, B, A components. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplGetAudioChannelTypeName](#ga68e161e2ac341e38d31651a0bba4f6c3) (const [fplAudioChannelType](#gac3aeb4837a20dbe686852ec9d2aeddc1) type)<br>Audio speaker layout operator overloads for C++. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const [fplSettings](fplSettings-Struct-Reference) \* | [fplGetCurrentSettings](#ga9c6f276be6dc57dac7eadcf4807a6b4a) (void)<br>Gets the current settings. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplInputBackendMaskDisable](#ga4a553b9ebc3a77a9f7e878e7aa808463) ([fplInputBackendMask](fplInputBackendMask-Struct-Reference) \*mask, const [fplInputBackendType](#gac79f2e90e55071ee79ac90fe8e4cf849) type)<br>Clears the bit for the given backend type in the mask. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplInputBackendMaskEnable](#gac387c758bb8ac9694a73c0eaf48cb55a) ([fplInputBackendMask](fplInputBackendMask-Struct-Reference) \*mask, const [fplInputBackendType](#gac79f2e90e55071ee79ac90fe8e4cf849) type)<br>Sets the bit for the given backend type in the mask. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplInputBackendMaskIsEnabled](#ga1ddb0806c027950f483a8821bf3438c7) (const [fplInputBackendMask](fplInputBackendMask-Struct-Reference) \*mask, const [fplInputBackendType](#gac79f2e90e55071ee79ac90fe8e4cf849) type)<br>Returns true when the given backend type bit is set in the mask. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) [fplSettings](fplSettings-Struct-Reference) | [fplMakeDefaultSettings](#ga2c7886820381ce83a5daab3084181747) (void)<br>Creates a full settings structure containing default values. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplPlatformGetResultName](#gad90fe6ef63d757ebd3f981165393b994) (const [fplPlatformResultType](#ga2d62d27b8eee7115fa748e8776e1b32b) type)<br>Gets the string representation of a platform result type. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetDefaultAudioSettings](#ga0bc08cbbebed2aa35381f4701db29e24) ([fplAudioSettings](fplAudioSettings-Struct-Reference) \*audio)<br>Resets the given audio settings to default settings (S16 PCM, 48 kHz, 2 Channels). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetDefaultConsoleSettings](#gab044ea94189d70efa60509a226ad07fd) ([fplConsoleSettings](fplConsoleSettings-Struct-Reference) \*console)<br>Resets the given console settings container to default settings. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetDefaultGamepadSettings](#gac1e063fed40cb3ce80f882ab7a54c12f) ([fplGamepadSettings](fplGamepadSettings-Struct-Reference) \*gamepadSettings)<br>Resets the given gamepad settings container to default values. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetDefaultInputSettings](#ga0c7070651511b606097ba00b2d49d2a4) ([fplInputSettings](fplInputSettings-Struct-Reference) \*input)<br>Resets the given input settings container to default values. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetDefaultSettings](#gac8ccc0c564c5f377fe8bc11de5a559f0) ([fplSettings](fplSettings-Struct-Reference) \*settings)<br>Resets the given settings container to default values for window, video, audio, etc. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetDefaultVideoSettings](#gaf5abead0c2d9f7859647fb36ae0bb5da) ([fplVideoSettings](fplVideoSettings-Struct-Reference) \*video)<br>Resets the given video settings to default values. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) void | [fplSetDefaultWindowSettings](#gaf25bec09ab291fed01f325ad04f33a75) ([fplWindowSettings](fplWindowSettings-Struct-Reference) \*window)<br>Resets the given window settings container to default settings. |

<a name="details"></a>
## Detailed Description

This category contains global settings structures/enumerations and functions to initialize/set them.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="ga57e032503be4e0139411008079f6a0bc"></a>
## FPL_GAMEPAD_MAPPING_RESOLVE_CALLBACK

```c
#define FPL_GAMEPAD_MAPPING_RESOLVE_CALLBACK ( name)
```

Defines a prototype for a gamepad mapping resolver function.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | name | The name of the function. |

> **Returns:** A boolean indicating the result.

Definition at line [7355](final-platform-layer-h#l07355) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaa9486f3a7b552b951cac63c24d32f928"></a>
## FPL_MAX_AUDIO_CHANNEL_COUNT

```c
#define FPL_MAX_AUDIO_CHANNEL_COUNT
```

Maximum number of audio channels.

Definition at line [6910](final-platform-layer-h#l06910) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga38b67e2ada9333c4fe0b813e99c5736f"></a>
## FPL_MAX_INPUT_BACKEND_COUNT

```c
#define FPL_MAX_INPUT_BACKEND_COUNT
```

Maximum number of input backends that can be active at once.

Definition at line [7435](final-platform-layer-h#l07435) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaf4cb90328d76d2d74de52f92eed8cae3"></a>
## FPL_MAX_OPENGL_FALLBACK_VERSION_COUNT

```c
#define FPL_MAX_OPENGL_FALLBACK_VERSION_COUNT
```

OpenGLContextFlags operator overloads for C++.

Maximum number of versions in [fplOpenGLSettings::fallbackVersions](fplOpenGLSettings-Struct-Reference#a36862e72e7c618c8114c948ba87fe010).

Definition at line [6505](final-platform-layer-h#l06505) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-typedef-members"></a>
## Typedef Documentation

<a name="ga28906cd41149ce74fbbffa31ab3ff2f2"></a>
## fpl_audio_client_read_callback

```c
typedef uint32_t fpl_audio_client_read_callback(const fplAudioFormat *deviceFormat, const uint32_t frameCount, void *outputSamples, void *userData)
```

A function definition for a callback that is called to read audio samples from the client.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | deviceFormat | Reference to the source audio format structure [fplAudioFormat](fplAudioFormat-Struct-Reference). |
| \[in\] | frameCount | The number of frames the client should write at max. |
| \[out\] | outputSamples | Reference to the target samples. |
| \[in\] | userData | Reference to the user data specified in [fplAudioSettings](fplAudioSettings-Struct-Reference). |

> **Returns:** Returns the number of written frames.

> **See also:** [Setting the client callback](Audio-Initialization-Usage#subsection_category_audio_general_default_init_clientcallback)

Definition at line [7086](final-platform-layer-h#l07086) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga48f84bbce02ab3aa1e3f9d9a6a8db571"></a>
## fpl_gamepad_mapping_resolver_callback

```c
typedef bool fpl_gamepad_mapping_resolver_callback(const fplGamepadInfo *info, fplGamepadMapping *outMapping, void *userData)
```

Optional callback invoked once per controller connect on raw-HID gamepad backends (DirectInput, Linux joystick/evdev, etc.) to install a custom [fplGamepadMapping](fplGamepadMapping-Struct-Reference) for the device.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | info | Backend-built description of the device that just connected. |
| \[out\] | outMapping | Mapping to fill in when the resolver wants to override the default convention. |
| \[in\] | userData | Opaque pointer the user supplied via [fplGamepadSettings](fplGamepadSettings-Struct-Reference). |

> **Returns:** true to install
> 
> `outMapping`
> for this device, false to fall back to the default convention.

> **Note:** The callback runs once at connect time on the platform input thread; do not block.

Definition at line [7366](final-platform-layer-h#l07366) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga96104e051a5b0214b64104163dcf5894"></a>
## fpl_memory_allocate_callback

```c
typedef void * fpl_memory_allocate_callback(void *userData, const size_t size, const size_t alignment)
```

A function definition for a custom memory allocation callback.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | userData | Reference to opaque user data. |
| \[in\] | size | The size to be allocated. |
| \[in\] | alignment | The alignment in bytes. |

> **Returns:** Returns a reference to the allocated memory.

Definition at line [7504](final-platform-layer-h#l07504) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga517f19ef3e432b7e2b7758c77548053d"></a>
## fpl_memory_release_callback

```c
typedef void fpl_memory_release_callback(void *userData, void *ptr)
```

A function definition for a custom memory release callback.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | userData | Reference to opaque user data. |
| \[in\] | ptr | Reference to the memory to be released. |

Definition at line [7511](final-platform-layer-h#l07511) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga6dd4b37ffd052f5dd932294b74f7271f"></a>
## fpl_window_event_callback

```c
typedef bool fpl_window_event_callback(const fplPlatformType platformType, void *windowState, void *rawEventData, void *userData)
```

A function definition for a callback executed for each raw window event.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | platformType | The current platform type [fplPlatformType](#gacd1fb91ca6bc11081b1694e14cae9b04). |
| \[in,out\] | windowState | Reference to the opaque window state, mapping to the actual internal window state. |
| \[in\] | rawEventData | Reference to the raw event data structure for the current OS (XEvent for POSIX, MSG for Win32, etc.). |
| \[in\] | userData | Reference to the specific user data specified in [fplWindowCallbacks](fplWindowCallbacks-Struct-Reference). |

> **Returns:** Needs to return true if the event is handled, false otherwise.

Definition at line [7165](final-platform-layer-h#l07165) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga73956e87bf84101af6641038448ab53a"></a>
## fpl_window_exposed_callback

```c
typedef fpl_window_event_callback fpl_window_exposed_callback
```

A function definition for a callback executed when the window needs to be exposed/repainted.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | platformType | The current platform type [fplPlatformType](#gacd1fb91ca6bc11081b1694e14cae9b04). |
| \[in,out\] | windowState | Reference to the opaque window state, mapping to internal window state. |
| \[in\] | rawEventData | Reference to the raw event data structure for the current OS (XEvent for POSIX, MSG for Win32, etc.). |
| \[in\] | userData | Reference to the specific user data specified in [fplWindowCallbacks](fplWindowCallbacks-Struct-Reference). |

> **Returns:** Needs to return true if the event is handled, false otherwise.

Definition at line [7175](final-platform-layer-h#l07175) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga0ef120b67d6a3cb44d5b5e4f532a3d16"></a>
## fplAudioFormatU64

```c
typedef uint64_t fplAudioFormatU64
```

Encoded audio format in 64-bit (\[63\] Unused 8-bit, Type 8-bit, Channels 16-bit, Sample rate 32-bit \[0\]).

Definition at line [6983](final-platform-layer-h#l06983) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaaaff3c004b73d132c266955770b191a2"></a>
## fplVulkanValidationLayerCallback

```c
typedef void fplVulkanValidationLayerCallback(void *userData, const char *message, const uint32_t messageSeverity, const uint32_t messageType, const void *debugUtilsMessengerCallbackData)
```

A function definition for the debug callback that is called, when the validation layer writes something.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | userData | Reference to opaque user data. |
| \[in\] | message | The message from the validation layer. |
| \[in\] | messageSeverity | The severity of the message. |
| \[in\] | messageType | The type of the message. |
| \[in\] | debugUtilsMessengerCallbackData | Reference to the debug utils messenger callback data. |

Definition at line [6556](final-platform-layer-h#l06556) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="gac41feaa9de380bc3fff766c37c62579c"></a>
## fplAudioBackendType

```c
enum fplAudioBackendType
```

An enumeration of audio backend types.

| Name | Description |
|---|---|
| <a name="ggac41feaa9de380bc3fff766c37c62579ca905e0bf0d893490a7a27be82320f9226"></a>fplAudioBackendType_None | No audio backend. |
| <a name="ggac41feaa9de380bc3fff766c37c62579caaac3c0b2fa5aa8562e9c92bad3c42bea"></a>fplAudioBackendType_Auto | Auto detect audio backend. |
| <a name="ggac41feaa9de380bc3fff766c37c62579cace8b2895002005c692ca71e20b025642"></a>fplAudioBackendType_DirectSound | DirectSound audio backend. |
| <a name="ggac41feaa9de380bc3fff766c37c62579ca43d59aa707aec88b50a63077337b0bf4"></a>fplAudioBackendType_WASAPI | WASAPI audio backend. |
| <a name="ggac41feaa9de380bc3fff766c37c62579ca5ff65282709902df87cb930e62c955b0"></a>fplAudioBackendType_Alsa | ALSA audio backend. |
| <a name="ggac41feaa9de380bc3fff766c37c62579cab70b9171b911e8a1ea894bc4ee3f452b"></a>fplAudioBackendType_PulseAudio | PulseAudio audio backend. |
| <a name="ggac41feaa9de380bc3fff766c37c62579ca9e3c3638ac4324e544e920f144908a9b"></a>fplAudioBackendType_PipeWire | PipeWire audio backend. |
| <a name="ggac41feaa9de380bc3fff766c37c62579cab7604556aa3d7352cf5dd505857da8d4"></a>fplAudioBackendType_OSS | OSS audio backend. |
| <a name="ggac41feaa9de380bc3fff766c37c62579ca49eed2d9a0fb2ab48f2ef8d773cb80b1"></a>fplAudioBackendType_First | First [fplAudioBackendType](#gac41feaa9de380bc3fff766c37c62579c). |
| <a name="ggac41feaa9de380bc3fff766c37c62579ca54aceea84988d866c846d4bd8a25cccd"></a>fplAudioBackendType_Last | Last [fplAudioBackendType](#gac41feaa9de380bc3fff766c37c62579c). |

Definition at line [6666](final-platform-layer-h#l06666) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaf850039ce502362733468fea366cda55"></a>
## fplAudioChannelLayout

```c
enum fplAudioChannelLayout
```

An enumeration of audio channel layouts.

| Name | Description |
|---|---|
| <a name="ggaf850039ce502362733468fea366cda55acac7a1d2b3744c58a58878cbc9184119"></a>fplAudioChannelLayout_Unsupported | Unsupported Audio Channel Layout. |
| <a name="ggaf850039ce502362733468fea366cda55a384da5e0ba0863039874573f537869e0"></a>fplAudioChannelLayout_Automatic | Automatic Audio Channel Layout (based on number of channels and/or sound device). |
| <a name="ggaf850039ce502362733468fea366cda55ae44af13773ac15c4500c199ffe13c586"></a>fplAudioChannelLayout_Mono | Mono Audio Channel Layout (1.0, Single Channel: Front). |
| <a name="ggaf850039ce502362733468fea366cda55a9d2ace0906c630ddea031217ee024542"></a>fplAudioChannelLayout_Stereo | Stereo Audio Channel Layout (2.0, 2 Channels: Front). |
| <a name="ggaf850039ce502362733468fea366cda55a60fcf472127761641bb9571bbfdfffde"></a>fplAudioChannelLayout_2_1 | 2.1 Audio Channel Layout (2.1, 3 Channels: Front, LFE). |
| <a name="ggaf850039ce502362733468fea366cda55ad0c245728f7adf948fbcce0f334e6244"></a>fplAudioChannelLayout_3_0_Surround | 3.0 Surround Audio Channel Layout (3.0, 3 Channels: Front/F-Center). |
| <a name="ggaf850039ce502362733468fea366cda55a8616cf35f43cae90874270ca5de5d666"></a>fplAudioChannelLayout_4_0_Quad | 4.0 Quad Audio Channel Layout (4.0 Quad, 4 Channels: Front/Back). |
| <a name="ggaf850039ce502362733468fea366cda55a31f2bab4c4a968bdb6196df6f198515c"></a>fplAudioChannelLayout_4_0_Surround | 4.0 Surround Audio Channel Layout (4.0 Surround, 4 Channels: Front/F-Center/B-Center). |
| <a name="ggaf850039ce502362733468fea366cda55a1cfdb8c81fe2ef38415dc50b452f760e"></a>fplAudioChannelLayout_4_1 | 4.1 Audio Channel Layout (4.1, 5 Channels: Front/LFE/Back). |
| <a name="ggaf850039ce502362733468fea366cda55a9dfdaf0a7800b4b55ef46f82f659f9d2"></a>fplAudioChannelLayout_5_0_Surround | 5.0 Audio Channel Layout (5.0, 5 Channels: Front/Center/Back). |
| <a name="ggaf850039ce502362733468fea366cda55abb5c8787333e6b894e607d40254a9e5d"></a>fplAudioChannelLayout_5_1 | 5.1 Audio Channel Layout (5.1, 6 Channels: Front/Center/LFE/Side). |
| <a name="ggaf850039ce502362733468fea366cda55ab00ff549f528a2f3f419e5daffdece5b"></a>fplAudioChannelLayout_6_1 | 6.1 Audio Channel Layout (6.1, 7 Channels: Front/F-Center/LFE/B-Center/Side). |
| <a name="ggaf850039ce502362733468fea366cda55ab4815f06ef6de85b5639a4f960f683b6"></a>fplAudioChannelLayout_7_1 | 7.1 Audio Channel Layout (7.1, 8 Channels: Front/Center/LFE/Back/Side). |
| <a name="ggaf850039ce502362733468fea366cda55a87dbd6cd06cadd0b0e925284dfdc3066"></a>fplAudioChannelLayout_First | First Audio Channel Layout. |
| <a name="ggaf850039ce502362733468fea366cda55a43912d5509644196a367afeb9816cbd6"></a>fplAudioChannelLayout_Last | Last Audio Channel Layout. |

Definition at line [6782](final-platform-layer-h#l06782) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gac3aeb4837a20dbe686852ec9d2aeddc1"></a>
## fplAudioChannelType

```c
enum fplAudioChannelType
```

An enumeration of audio channel types.

| Name | Description |
|---|---|
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1ad2e8fb82cd9f288fb4d17fca19b927f2"></a>fplAudioChannelType_None | No or unknown audio channel. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a17b58a1cd003f506f815a27853e6c1ce"></a>fplAudioChannelType_FrontLeft | Front left. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a66fb1f77ff16cb644dac3656c23d4f6c"></a>fplAudioChannelType_FrontRight | Front right. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1ac6a2ba136add156643863443024b40b3"></a>fplAudioChannelType_FrontCenter | Front center. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a8d9fe21893b4bdc3574be59f679df53f"></a>fplAudioChannelType_LowFrequency | Low Frequency. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a3e1c1d164abb482786c7d5ebc2657bbd"></a>fplAudioChannelType_BackLeft | Back left. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1abea044b75ef6b0c86fb0278e3c83b068"></a>fplAudioChannelType_BackRight | Back right. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a131c383ad6cbb89360344560aed54e09"></a>fplAudioChannelType_FrontLeftOfCenter | Front left of center. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a19026e2485bb8a625e378ce37d305880"></a>fplAudioChannelType_FrontRightOfCenter | Front right of center. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1ada6b43f3375cb3018841d3fd6e13bf18"></a>fplAudioChannelType_BackCenter | Back center. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a198b2604d4783d212244942e89a9c80f"></a>fplAudioChannelType_SideLeft | Side left. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a5227d834036f335dbf60bbcc62bbb866"></a>fplAudioChannelType_SideRight | Side right. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a3f114059e3c2098e80e7bb7fb194b6ac"></a>fplAudioChannelType_TopCenter | Top center. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a9f66a9d144c97ac855836d07b24bc3af"></a>fplAudioChannelType_TopFrontLeft | Top front left. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1ab37471749af41254808ba392d7a428a8"></a>fplAudioChannelType_TopFrontCenter | Top front center. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1abbced4925b969380b31ec13d6a745925"></a>fplAudioChannelType_TopFrontRight | Top front right. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1adb2573fcc40b99f92ee07fa178d4c8c0"></a>fplAudioChannelType_TopBackLeft | Top back left. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a1f86d8b0f4ecc75a3ba1dcc69475677c"></a>fplAudioChannelType_TopBackCenter | Top back center. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a214c39500cf092074475abb6403d30c2"></a>fplAudioChannelType_TopBackRight | Top back right. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1ad3e5c9d6e99f72f3fb099435840c6c07"></a>fplAudioChannelType_AUX0 | AUX 0. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a585f8cd2a3a7ad78333123dd36e7df69"></a>fplAudioChannelType_AUX1 | AUX 1. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1af03ce6147895f888768952f500ca21b5"></a>fplAudioChannelType_AUX2 | AUX 2. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1ac3b3cbe67978e17b096cf7b1eedf24ca"></a>fplAudioChannelType_AUX3 | AUX 3. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1af4ef83ef140ff753343e4a7fe0aca47c"></a>fplAudioChannelType_AUX4 | AUX 4. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a432ab74e553dff540c425fcf5bbe3096"></a>fplAudioChannelType_AUX5 | AUX 5. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a1591d764065813b4a205ff654dfdac50"></a>fplAudioChannelType_AUX6 | AUX 6. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1ad85e564948f26577ce147eb927ab9ee8"></a>fplAudioChannelType_AUX7 | AUX 7. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a04e3c5d8534985ba7862985680a61a00"></a>fplAudioChannelType_AUX8 | AUX 8. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a38be4fc97bc2eb3576f6fe7df65325ac"></a>fplAudioChannelType_AUX9 | AUX 9. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a5bf2bcf93204cb103173f274053006d5"></a>fplAudioChannelType_AUX10 | AUX 10. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a723478b2559508f62fb2a4f85eff8d81"></a>fplAudioChannelType_AUX11 | AUX 11. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a2a0144fdfaa7fb653c297c59a3d2229c"></a>fplAudioChannelType_AUX12 | AUX 12. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a046560a1e6904c24be43e0fd5b88336b"></a>fplAudioChannelType_AUX13 | AUX 13. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1aa6285cb0cf6c664f4c909ed462bb05da"></a>fplAudioChannelType_AUX14 | AUX 14. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1ad2e2c6e18e35fea2365e4278e71fac7f"></a>fplAudioChannelType_AUX15 | AUX 15. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1a881cf41b5086716906dbcc0937ec557a"></a>fplAudioChannelType_First | First audio channel type. |
| <a name="ggac3aeb4837a20dbe686852ec9d2aeddc1ab8f78792d3403e0751c983ce89421b69"></a>fplAudioChannelType_Last | Last audio channel type. |

Definition at line [6819](final-platform-layer-h#l06819) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaba6abc83520fe2b1e3f7ddeca898d99a"></a>
## fplAudioDefaultFields

```c
enum fplAudioDefaultFields
```

An enumeration of audio default fields.

| Name | Description |
|---|---|
| <a name="ggaba6abc83520fe2b1e3f7ddeca898d99aaab6afbcdae557d825a9a057f8404886f"></a>fplAudioDefaultFields_None | No default fields. |
| <a name="ggaba6abc83520fe2b1e3f7ddeca898d99aaf06eaae2977e8634711477dcda878393"></a>fplAudioDefaultFields_BufferSize | Buffer size is default. |
| <a name="ggaba6abc83520fe2b1e3f7ddeca898d99aa3f8baf7a3b34d9582252f645122f215d"></a>fplAudioDefaultFields_SampleRate | Samples per second is default. |
| <a name="ggaba6abc83520fe2b1e3f7ddeca898d99aa00a547b14f9742d97b24453cbc222ba4"></a>fplAudioDefaultFields_Channels | Number of channels is default. |
| <a name="ggaba6abc83520fe2b1e3f7ddeca898d99aa09b834945fecb53ae27a9c8b6234a7a6"></a>fplAudioDefaultFields_Periods | Number of periods is default. |
| <a name="ggaba6abc83520fe2b1e3f7ddeca898d99aa5d6efdbc6ca42838bb3d499c1ca399c9"></a>fplAudioDefaultFields_Type | Audio format is default. |
| <a name="ggaba6abc83520fe2b1e3f7ddeca898d99aa3bcca0b9c8d96d55d266388eb6fd60e5"></a>fplAudioDefaultFields_ChannelLayout | Audio layout is default. |

Definition at line [6722](final-platform-layer-h#l06722) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga42197b1f5a01f861512df14fd9083589"></a>
## fplAudioFormatType

```c
enum fplAudioFormatType
```

An enumeration of audio format types.

| Name | Description |
|---|---|
| <a name="gga42197b1f5a01f861512df14fd9083589aa28f38badb487d30b3750a3f14e3ba97"></a>fplAudioFormatType_None | No audio format. |
| <a name="gga42197b1f5a01f861512df14fd9083589a18ac4011ef55a0b20ccf05106f16ed71"></a>fplAudioFormatType_U8 | Unsigned 8-bit integer PCM. |
| <a name="gga42197b1f5a01f861512df14fd9083589a920c1db837155c92578088142bd60446"></a>fplAudioFormatType_S16 | Signed 16-bit integer PCM. |
| <a name="gga42197b1f5a01f861512df14fd9083589a86903fe2bc5f154664950c3ea988eb30"></a>fplAudioFormatType_S24 | Signed 24-bit integer PCM. |
| <a name="gga42197b1f5a01f861512df14fd9083589aa94f4da3254d4b5d5ad11c8439282da3"></a>fplAudioFormatType_S32 | Signed 32-bit integer PCM. |
| <a name="gga42197b1f5a01f861512df14fd9083589acf65bc8923c5871f626b8da576000469"></a>fplAudioFormatType_S64 | Signed 64-bit integer PCM. |
| <a name="gga42197b1f5a01f861512df14fd9083589ac4b9862527547fa85cf436ce2ac78a16"></a>fplAudioFormatType_F32 | 32-bit IEEE_FLOAT. |
| <a name="gga42197b1f5a01f861512df14fd9083589a3137acec676407bf3a6bec9c42a3137c"></a>fplAudioFormatType_F64 | 64-bit IEEE_FLOAT. |
| <a name="gga42197b1f5a01f861512df14fd9083589ae0d2a580a84614138d3ecc36b8887fb2"></a>fplAudioFormatType_First | First [fplAudioFormatType](#ga42197b1f5a01f861512df14fd9083589). |
| <a name="gga42197b1f5a01f861512df14fd9083589a8d5b606d7d83b5537271c1b964bc1f27"></a>fplAudioFormatType_Last | Last [fplAudioFormatType](#ga42197b1f5a01f861512df14fd9083589). |

Definition at line [6694](final-platform-layer-h#l06694) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gae308dc8b1cf8ec640392c1f87dfc1cd7"></a>
## fplAudioLatencyType

```c
enum fplAudioLatencyType
```

[fplAudioDefaultFields](#gaba6abc83520fe2b1e3f7ddeca898d99a) operator overloads for C++.

An enumeration of audio latency types.

| Name | Description |
|---|---|
| <a name="ggae308dc8b1cf8ec640392c1f87dfc1cd7ae9f6360f8505f643de46603e4f3739c0"></a>fplAudioLatencyType_Conservative | Conservative latency. |
| <a name="ggae308dc8b1cf8ec640392c1f87dfc1cd7a9c6a42bfac77debbbfef418641e1119a"></a>fplAudioLatencyType_Low | Low latency. |

Definition at line [6745](final-platform-layer-h#l06745) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga12cd2fd91607175630e7db218d0dc932"></a>
## fplAudioMode

```c
enum fplAudioMode
```

An enumeration of audio modes that combines conservative/latency and exclusive/shared.

| Name | Description |
|---|---|
| <a name="gga12cd2fd91607175630e7db218d0dc932acb669edca3598bfa98714dc7304e6817"></a>fplAudioMode_Shared_Conservative | Shared Conservative. |
| <a name="gga12cd2fd91607175630e7db218d0dc932a64a10f381227ed71d64f8f53cd5cff34"></a>fplAudioMode_Exclusive_Conservative | Exclusive Conservative. |
| <a name="gga12cd2fd91607175630e7db218d0dc932aa5b32364ca808344720e05df134adabe"></a>fplAudioMode_Shared_LowLatency | Shared Low Latency. |
| <a name="gga12cd2fd91607175630e7db218d0dc932a4628b6b7da070550af89ccb8b9f5d49d"></a>fplAudioMode_Exclusive_LowLatency | Exclusive Low Latency. |

Definition at line [6767](final-platform-layer-h#l06767) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga93b24df4efd61875f4f9463f8a1a4fce"></a>
## fplAudioShareMode

```c
enum fplAudioShareMode
```

An enumeration of audio share modes.

| Name | Description |
|---|---|
| <a name="gga93b24df4efd61875f4f9463f8a1a4fceac9f56e73af7ef146bf2d951f1d9346c7"></a>fplAudioShareMode_Shared | Shared mode. |
| <a name="gga93b24df4efd61875f4f9463f8a1a4fcea2de49295cb994a6e3e8f3505b2852612"></a>fplAudioShareMode_Exclusive | Exclusive mode. |

Definition at line [6756](final-platform-layer-h#l06756) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga1322a27de1d2b151a61b95e1c82e27dc"></a>
## fplImageType

```c
enum fplImageType
```

An enumeration of image types.

| Name | Description |
|---|---|
| <a name="gga1322a27de1d2b151a61b95e1c82e27dca0a3ccc92c4d950a81912eec355bf1167"></a>fplImageType_None | No image type. |
| <a name="gga1322a27de1d2b151a61b95e1c82e27dcad88b259573f152a89fba2d5e0c37eeb5"></a>fplImageType_RGBA | RGBA image type. |

Definition at line [7135](final-platform-layer-h#l07135) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga293c13e9c1e86f845da8815f01cc254d"></a>
## fplInitFlags

```c
enum fplInitFlags
```

An enumeration of initialization flags.

| Name | Description |
|---|---|
| <a name="gga293c13e9c1e86f845da8815f01cc254da069aa4daf9c64655d47716e0d9e5b3c3"></a>fplInitFlags_None | No init flags. |
| <a name="gga293c13e9c1e86f845da8815f01cc254daba969105be04aa6549994893bc6a9deb"></a>fplInitFlags_Console | Create a console window. |
| <a name="gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b"></a>fplInitFlags_Window | Create the main window, additional windows come from [fplWindowCreate()](Window-functions-for-a-given-window#gaeacf23543e106a495088f3e217650dc2). |
| <a name="gga293c13e9c1e86f845da8815f01cc254daa2f4e11552d64bfa87c5590d6594b5d4"></a>fplInitFlags_Video | Use a video backbuffer (This flag ensures that [fplInitFlags_Window](#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b) is included always). |
| <a name="gga293c13e9c1e86f845da8815f01cc254da101d3d98948fd70f2ed649f1654afda8"></a>fplInitFlags_Audio | Use asynchronous audio playback. |
| <a name="gga293c13e9c1e86f845da8815f01cc254da30df3e6c2015ed3459778de61a5deab9"></a>fplInitFlags_Gamepad | Enable the gamepad input source. Initializes the input subsystem if not already requested. |
| <a name="gga293c13e9c1e86f845da8815f01cc254da2784b83459ea048b61ab9677563fc367"></a>fplInitFlags_Keyboard | Enable the keyboard input source. Initializes the input subsystem if not already requested. |
| <a name="gga293c13e9c1e86f845da8815f01cc254da112aba4a33d19255a236b8d069935f7e"></a>fplInitFlags_Mouse | Enable the mouse input source. Initializes the input subsystem if not already requested. |
| <a name="gga293c13e9c1e86f845da8815f01cc254daf5d018cc23ab7e332965395105ef7b9f"></a>fplInitFlags_Network | Initialize the network subsystem (sockets, name resolution, ping), see [Network basics](Network-basics). |
| <a name="gga293c13e9c1e86f845da8815f01cc254daaf7a0dcd15148cf792c916a53f59bdb6"></a>fplInitFlags_Input | Convenience alias enabling keyboard, mouse and gamepad input sources together. |
| <a name="gga293c13e9c1e86f845da8815f01cc254da1efcac3983d042db1f6266af67535a71"></a>fplInitFlags_All | All init flags. |

Definition at line [6368](final-platform-layer-h#l06368) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gac79f2e90e55071ee79ac90fe8e4cf849"></a>
## fplInputBackendType

```c
enum fplInputBackendType
```

InputSourceType operator overloads for C++.

Identifies a concrete input backend implementation.

| Name | Description |
|---|---|
| <a name="ggac79f2e90e55071ee79ac90fe8e4cf849a8be0d5dc8b8ef4d1aa5baa3d22696de6"></a>fplInputBackendType_None | Unknown / no backend. |
| <a name="ggac79f2e90e55071ee79ac90fe8e4cf849a2d434c9e25a4701cddcaf957e00f7c04"></a>fplInputBackendType_Auto | Use platform default backends. |
| <a name="ggac79f2e90e55071ee79ac90fe8e4cf849ae85bcb386889ff9f46841b68260f6851"></a>fplInputBackendType_XInput | XInput gamepad backend (Windows). |
| <a name="ggac79f2e90e55071ee79ac90fe8e4cf849a22b6bfcd258d43db553e9877e8eebece"></a>fplInputBackendType_DInput | DirectInput8 gamepad backend (Windows). |
| <a name="ggac79f2e90e55071ee79ac90fe8e4cf849a0821b13813f176da4540cf39454cd643"></a>fplInputBackendType_LinuxJoystick | /dev/input/jsX legacy joystick backend (Linux). |
| <a name="ggac79f2e90e55071ee79ac90fe8e4cf849a5bbcf61fec6fec41b9abb7259fb64c93"></a>fplInputBackendType_X11Kbm | X11 keyboard/mouse backend (Unix/Linux). |
| <a name="ggac79f2e90e55071ee79ac90fe8e4cf849a93b0957f41d99effdf70d1e47b249616"></a>fplInputBackendType_Win32 | Win32 keyboard/mouse backend (Windows). |
| <a name="ggac79f2e90e55071ee79ac90fe8e4cf849a87edf0b6df0c215df41e8f0901e9d613"></a>fplInputBackendType_First | First valid backend type identifier. |
| <a name="ggac79f2e90e55071ee79ac90fe8e4cf849ac18b543a52a66ad105ad13fe4220ecb5"></a>fplInputBackendType_Last | Last valid backend type identifier. |

Definition at line [7413](final-platform-layer-h#l07413) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga21669fd84cb010b7a08385106ca6d2d0"></a>
## fplInputSourceType

```c
enum fplInputSourceType
```

A bitmask of input source kinds (keyboard, mouse, gamepad).

| Name | Description |
|---|---|
| <a name="gga21669fd84cb010b7a08385106ca6d2d0ae3c156e9948451ed3994e92e984fac7c"></a>fplInputSourceType_None | No input source. |
| <a name="gga21669fd84cb010b7a08385106ca6d2d0a5183927096ec1552ed3e2822fccd1db2"></a>fplInputSourceType_Keyboard | Keyboard input source. |
| <a name="gga21669fd84cb010b7a08385106ca6d2d0a5e866a7e90511bb9cef59b023b9cd96e"></a>fplInputSourceType_Mouse | Mouse input source. |
| <a name="gga21669fd84cb010b7a08385106ca6d2d0a634c5851d67be95635e98193f1688e93"></a>fplInputSourceType_Gamepad | Gamepad input source. |
| <a name="gga21669fd84cb010b7a08385106ca6d2d0a9bde35ac6d49787030bcac0ef584766e"></a>fplInputSourceType_All | All input sources. |

Definition at line [7394](final-platform-layer-h#l07394) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga66afd44b120695731984f654a77d38b8"></a>
## fplMemoryAllocationMode

```c
enum fplMemoryAllocationMode
```

An enumeration of dynamic memory allocation modes.

| Name | Description |
|---|---|
| <a name="gga66afd44b120695731984f654a77d38b8aef11e909f6e1ea7ddd99a9e6e31d216a"></a>fplMemoryAllocationMode_Automatic | Use OS memory allocation. |
| <a name="gga66afd44b120695731984f654a77d38b8ad71254571d0fabf9f618789874a5e10f"></a>fplMemoryAllocationMode_Custom | Use custom memory allocation. |

Definition at line [7517](final-platform-layer-h#l07517) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga72169556d1dcb4c1c13928344c65ea38"></a>
## fplOpenGLCompatibilityFlags

```c
enum fplOpenGLCompatibilityFlags
```

An enumeration of OpenGL compatibility flags.

| Name | Description |
|---|---|
| <a name="gga72169556d1dcb4c1c13928344c65ea38a99c4e6912d263e213cb1b98c88fef625"></a>fplOpenGLCompatibilityFlags_Legacy | Use legacy context. |
| <a name="gga72169556d1dcb4c1c13928344c65ea38a9fec95849289b0a1a4df9e5b6e5f8fb5"></a>fplOpenGLCompatibilityFlags_Core | Use core profile. |
| <a name="gga72169556d1dcb4c1c13928344c65ea38adf4f820b23f39ba792f72dd5f3f04a7e"></a>fplOpenGLCompatibilityFlags_Compatibility | Use compatibility profile. |
| <a name="gga72169556d1dcb4c1c13928344c65ea38ad2e94c64a95160ca8cefe9785f3b973f"></a>fplOpenGLCompatibilityFlags_Forward | Remove features marked as deprecated. |

Definition at line [6478](final-platform-layer-h#l06478) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga70a1ac20c4e2553f8861f84626201595"></a>
## fplOpenGLContextFlags

```c
enum fplOpenGLContextFlags
```

An enumeration of OpenGL context flags, requested for a modern context in addition to its profile.

| Name | Description |
|---|---|
| <a name="gga70a1ac20c4e2553f8861f84626201595a7b296a6a6032dfcf39ed8a0e7f24330d"></a>fplOpenGLContextFlags_None | No context flags. |
| <a name="gga70a1ac20c4e2553f8861f84626201595a61c177d72c168c92c441e71553ad08f1"></a>fplOpenGLContextFlags_Debug | Debug context (GL_CONTEXT_FLAG_DEBUG_BIT), for the debug output of KHR_debug. |
| <a name="gga70a1ac20c4e2553f8861f84626201595a75bd76f6e31f77a3293dc0a4866ab2a2"></a>fplOpenGLContextFlags_NoError | Context without error checking (GL_CONTEXT_FLAG_NO_ERROR_BIT), needs WGL_ARB_create_context_no_error or GLX_ARB_create_context_no_error and cannot be combined with [fplOpenGLContextFlags_Debug](#gga70a1ac20c4e2553f8861f84626201595a61c177d72c168c92c441e71553ad08f1). |

Definition at line [6493](final-platform-layer-h#l06493) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga2d62d27b8eee7115fa748e8776e1b32b"></a>
## fplPlatformResultType

```c
enum fplPlatformResultType
```

An enumeration of platform result types.

| Name | Description |
|---|---|
| <a name="gga2d62d27b8eee7115fa748e8776e1b32bacf70048909701e3d2b2f4731c16c42fb"></a>fplPlatformResultType_FailedNetwork | Network initialization failed. |
| <a name="gga2d62d27b8eee7115fa748e8776e1b32ba20032a1d1424d158e8907889d7b0b32b"></a>fplPlatformResultType_FailedWindow | Window creation failed. |
| <a name="gga2d62d27b8eee7115fa748e8776e1b32ba3fc99b068299fee9024539d3e6ad581f"></a>fplPlatformResultType_FailedAudio | Audio initialization failed. |
| <a name="gga2d62d27b8eee7115fa748e8776e1b32ba9f6c6532eaf2c5147b8965afb5848852"></a>fplPlatformResultType_FailedVideo | Video initialization failed. |
| <a name="gga2d62d27b8eee7115fa748e8776e1b32ba0ded268b2d1b34465c1ea0ced1cbdb5a"></a>fplPlatformResultType_FailedPlatform | Platform initialization failed. |
| <a name="gga2d62d27b8eee7115fa748e8776e1b32ba31df44831cf86ed759c3c2d1593ae770"></a>fplPlatformResultType_OutOfMemory | Failed allocating required memory. |
| <a name="gga2d62d27b8eee7115fa748e8776e1b32ba7fbf647e0c9754784ee92f4c8897cec2"></a>fplPlatformResultType_AlreadyInitialized | Platform is already initialized. |
| <a name="gga2d62d27b8eee7115fa748e8776e1b32baa1fb2febf7dc9846100187c051236acf"></a>fplPlatformResultType_NotInitialized | Platform is not initialized. |
| <a name="gga2d62d27b8eee7115fa748e8776e1b32ba3b9561ff208750be58acf342200d4ccf"></a>fplPlatformResultType_Success | Everything is fine. |
| <a name="gga2d62d27b8eee7115fa748e8776e1b32ba4cb72e253ca64061571069fa4f245b24"></a>fplPlatformResultType_First | First [fplPlatformResultType](#ga2d62d27b8eee7115fa748e8776e1b32b). |
| <a name="gga2d62d27b8eee7115fa748e8776e1b32ba1e710c361f9b8af2a527f3c381ce567e"></a>fplPlatformResultType_Last | Last [fplPlatformResultType](#ga2d62d27b8eee7115fa748e8776e1b32b). |

Definition at line [6419](final-platform-layer-h#l06419) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gacd1fb91ca6bc11081b1694e14cae9b04"></a>
## fplPlatformType

```c
enum fplPlatformType
```

InitFlags operator overloads for C++.

An enumeration of platform types.

| Name | Description |
|---|---|
| <a name="ggacd1fb91ca6bc11081b1694e14cae9b04aaff785090f8e5feda07cb6fdb3590204"></a>fplPlatformType_Unknown | Unknown platform. |
| <a name="ggacd1fb91ca6bc11081b1694e14cae9b04ac10420c812af62d7b1f2c5f05ba6c837"></a>fplPlatformType_Windows | Windows platform. |
| <a name="ggacd1fb91ca6bc11081b1694e14cae9b04a45a66184610209d23e8e65cee17472e6"></a>fplPlatformType_Linux | Linux platform. |
| <a name="ggacd1fb91ca6bc11081b1694e14cae9b04af26907e38eedfa640842606e1737be8e"></a>fplPlatformType_Unix | Unix platform. |
| <a name="ggacd1fb91ca6bc11081b1694e14cae9b04aed65968478dadabffef74ecdfd7bd3d5"></a>fplPlatformType_First | First [fplPlatformType](#gacd1fb91ca6bc11081b1694e14cae9b04). |
| <a name="ggacd1fb91ca6bc11081b1694e14cae9b04ab0a70430e52a329722b07163dd986c79"></a>fplPlatformType_Last | Last [fplPlatformType](#gacd1fb91ca6bc11081b1694e14cae9b04). |

Definition at line [6399](final-platform-layer-h#l06399) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gacb041e380f4f8521a249aa9f4ef3e927"></a>
## fplVideoBackendType

```c
enum fplVideoBackendType
```

An enumeration of video backend types.

| Name | Description |
|---|---|
| <a name="ggacb041e380f4f8521a249aa9f4ef3e927a65d3333eebe9a9ba55e6aebe36a64ad2"></a>fplVideoBackendType_None | No video backend. |
| <a name="ggacb041e380f4f8521a249aa9f4ef3e927a6eb5fc6f67cb475eb3c40537cf19aa52"></a>fplVideoBackendType_Software | Software video backend. |
| <a name="ggacb041e380f4f8521a249aa9f4ef3e927adb4fe5ea9855956cf23d64912da1caef"></a>fplVideoBackendType_OpenGL | OpenGL video backend. |
| <a name="ggacb041e380f4f8521a249aa9f4ef3e927a2b3e5792b36f36fc0c9e10f71586664f"></a>fplVideoBackendType_Vulkan | Vulkan video backend. |
| <a name="ggacb041e380f4f8521a249aa9f4ef3e927ac3ccaed34e3a63dbcb63ce25ad00e9e4"></a>fplVideoBackendType_First | First video backend. |
| <a name="ggacb041e380f4f8521a249aa9f4ef3e927ae1bc035e665db43728d682c256b9a498"></a>fplVideoBackendType_Last | Last video backend. |

Definition at line [6457](final-platform-layer-h#l06457) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga412ee2e3f118841596a96a64199b37dc"></a>
## fplVulkanValidationLayerMode

```c
enum fplVulkanValidationLayerMode
```

An enumeration of Vulkan validation layer modes.

| Name | Description |
|---|---|
| <a name="gga412ee2e3f118841596a96a64199b37dcaacfa1e44bace2a9f5150dead22ccb6c7"></a>fplVulkanValidationLayerMode_Disabled | Do not use the validation. |
| <a name="gga412ee2e3f118841596a96a64199b37dcaf06b314e5c3a31ad7d70e4078419dd32"></a>fplVulkanValidationLayerMode_Optional | Enable validations when it's possible. |
| <a name="gga412ee2e3f118841596a96a64199b37dca954c337c53f067c97d4eece2fe009838"></a>fplVulkanValidationLayerMode_Required | Enable validations and stop when it's not supported. |

Definition at line [6562](final-platform-layer-h#l06562) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaf9255114ec4223d135b4f90963d89410"></a>
## fplVulkanValidationSeverity

```c
enum fplVulkanValidationSeverity
```

An enumeration of Vulkan validation layer logging severity.

| Name | Description |
|---|---|
| <a name="ggaf9255114ec4223d135b4f90963d89410a1e60247b8e23b421d4a10ea3dacd2d7b"></a>fplVulkanValidationSeverity_Off | Log nothing. |
| <a name="ggaf9255114ec4223d135b4f90963d89410a893f063ccda1671928fa1da0b6aa5800"></a>fplVulkanValidationSeverity_Error | Log error only. |
| <a name="ggaf9255114ec4223d135b4f90963d89410ad6999126b7347a4327bb1d2dbe4675a6"></a>fplVulkanValidationSeverity_Warning | Log warning and error. |
| <a name="ggaf9255114ec4223d135b4f90963d89410a847812ba795fcdb320e38e0c6f4662a7"></a>fplVulkanValidationSeverity_Info | Log warning, error, and info. |
| <a name="ggaf9255114ec4223d135b4f90963d89410a0f06ca8215c1d50c576b04848e4231a9"></a>fplVulkanValidationSeverity_Verbose | Log warning, error, info, and verbose. |
| <a name="ggaf9255114ec4223d135b4f90963d89410a1e99b201e3ed763f9e63c2a9e0d376bb"></a>fplVulkanValidationSeverity_All | Log everything. |

Definition at line [6575](final-platform-layer-h#l06575) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga56b305a3a99364bd850709a443303ab5"></a>
## fplWindowState

```c
enum fplWindowState
```

An enumeration containing the states of a window.

| Name | Description |
|---|---|
| <a name="gga56b305a3a99364bd850709a443303ab5a2d8524e4841abbde5f95d001e4840c2e"></a>fplWindowState_Unknown | Unknown state. |
| <a name="gga56b305a3a99364bd850709a443303ab5a89908396b191dec639b377f5d6fcaa31"></a>fplWindowState_Normal | Normal window state. |
| <a name="gga56b305a3a99364bd850709a443303ab5ad272fafc3da69ec51ae01122105d7936"></a>fplWindowState_Iconify | Iconify/Minimize window state. |
| <a name="gga56b305a3a99364bd850709a443303ab5ac1173899ca4eef051c6d9b7779e28599"></a>fplWindowState_Maximize | Maximize window state. |
| <a name="gga56b305a3a99364bd850709a443303ab5a578f2768e4a565ffffa09bd5b9f26d48"></a>fplWindowState_Fullscreen | Fullscreen state. |

Definition at line [7249](final-platform-layer-h#l07249) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaf32d466296dea395f5822d43c732ec43"></a>
## fplWindowVisibilityState

```c
enum fplWindowVisibilityState
```

An enumeration containing the visibility state of a window.

| Name | Description |
|---|---|
| <a name="ggaf32d466296dea395f5822d43c732ec43a35a2880f24d1996e781a593951a63b60"></a>fplWindowVisibilityState_Unknown | Unknown state. |
| <a name="ggaf32d466296dea395f5822d43c732ec43a76f341e39d8ed90513a613e5b750e7de"></a>fplWindowVisibilityState_Show | Window is visible. |
| <a name="ggaf32d466296dea395f5822d43c732ec43ae0e323992cfe6d93817cd1df9c42e7e4"></a>fplWindowVisibilityState_Hide | Window is hidden. |

Definition at line [7266](final-platform-layer-h#l07266) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga97d29d8149d5de8021ee2f0a8e3b5681"></a>
## fplCreateColorRGBA()

```c
fpl_common_api fplColor32 fplCreateColorRGBA ( const uint8_t r, const uint8_t g, const uint8_t b, const uint8_t a )
```

Creates a 32-bit color structure from the specified R, G, B, A components.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | r | The red component in range of 0-255. |
| \[in\] | g | The green component in range of 0-255. |
| \[in\] | b | The blue component in range of 0-255. |
| \[in\] | a | The alpha component in range of 0-255. |

> **Returns:** The resulting
> 
> [fplColor32](fplColor32-Union-Reference)
> .

<a name="ga68e161e2ac341e38d31651a0bba4f6c3"></a>
## fplGetAudioChannelTypeName()

```c
fpl_common_api const char * fplGetAudioChannelTypeName ( const fplAudioChannelType type)
```

Audio speaker layout operator overloads for C++.

Gets the name of the specified audio channel type.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | type | Audio channel type enumeration value [fplAudioChannelType](#gac3aeb4837a20dbe686852ec9d2aeddc1). |

> **Returns:** Returns the name of the audio channel type.

<a name="ga9c6f276be6dc57dac7eadcf4807a6b4a"></a>
## fplGetCurrentSettings()

```c
fpl_common_api const fplSettings * fplGetCurrentSettings ( void )
```

Gets the current settings.

> **Returns:** Returns a reference to the source settings structure
> 
> [fplSettings](fplSettings-Struct-Reference)
> .

> **See also:** [Tips](Initialization-Release#section_category_initialization_tips)

<a name="ga4a553b9ebc3a77a9f7e878e7aa808463"></a>
## fplInputBackendMaskDisable()

```c
fpl_common_api void fplInputBackendMaskDisable ( fplInputBackendMask * mask, const fplInputBackendType type )
```

Clears the bit for the given backend type in the mask.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | mask | Reference to the mask to modify. |
| \[in\] | type | The backend type to disable. |

<a name="gac387c758bb8ac9694a73c0eaf48cb55a"></a>
## fplInputBackendMaskEnable()

```c
fpl_common_api void fplInputBackendMaskEnable ( fplInputBackendMask * mask, const fplInputBackendType type )
```

Sets the bit for the given backend type in the mask.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in,out\] | mask | Reference to the mask to modify. |
| \[in\] | type | The backend type to enable. |

<a name="ga1ddb0806c027950f483a8821bf3438c7"></a>
## fplInputBackendMaskIsEnabled()

```c
fpl_common_api bool fplInputBackendMaskIsEnabled ( const fplInputBackendMask * mask, const fplInputBackendType type )
```

Returns true when the given backend type bit is set in the mask.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | mask | Reference to the mask to query. |
| \[in\] | type | The backend type to test. |

> **Returns:** Returns true when the bit of the backend type is set, false when it is not set, the mask is fpl_null or the type is not in the range of 0 to 31.

<a name="ga2c7886820381ce83a5daab3084181747"></a>
## fplMakeDefaultSettings()

```c
fpl_common_api fplSettings fplMakeDefaultSettings ( void )
```

Creates a full settings structure containing default values.

> **Returns:** Returns a default settings structure
> 
> [fplSettings](fplSettings-Struct-Reference)
> .

> **See also:** [Tips](Initialization-Release#section_category_initialization_tips)

<a name="gad90fe6ef63d757ebd3f981165393b994"></a>
## fplPlatformGetResultName()

```c
fpl_common_api const char * fplPlatformGetResultName ( const fplPlatformResultType type)
```

Gets the string representation of a platform result type.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | type | The platform result type enumeration value [fplPlatformResultType](#ga2d62d27b8eee7115fa748e8776e1b32b). |

> **Returns:** Returns the string representation of a platform result type.

> **See also:** [Result/Error checking](Initialization-Release#section_category_initialization_result)

<a name="ga0bc08cbbebed2aa35381f4701db29e24"></a>
## fplSetDefaultAudioSettings()

```c
fpl_common_api void fplSetDefaultAudioSettings ( fplAudioSettings * audio)
```

Resets the given audio settings to default settings (S16 PCM, 48 kHz, 2 Channels).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | audio | Reference to the target audio settings structure [fplAudioSettings](fplAudioSettings-Struct-Reference). |

> **Note:** This will not change any audio settings! To change the actual settings you have to pass the entire
> 
> [fplSettings](fplSettings-Struct-Reference)
> container as an argument in
> 
> [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)
> .

> **See also:** [Notes](Audio-Initialization-Usage#section_category_audio_general_notes)

<a name="gab044ea94189d70efa60509a226ad07fd"></a>
## fplSetDefaultConsoleSettings()

```c
fpl_common_api void fplSetDefaultConsoleSettings ( fplConsoleSettings * console)
```

Resets the given console settings container to default settings.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | console | Reference to the target structure [fplConsoleSettings](fplConsoleSettings-Struct-Reference). |

> **Note:** This will not change any console settings! To change the actual settings you have to pass the entire
> 
> [fplSettings](fplSettings-Struct-Reference)
> container as an argument in
> 
> [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)
> .

<a name="gac1e063fed40cb3ce80f882ab7a54c12f"></a>
## fplSetDefaultGamepadSettings()

```c
fpl_common_api void fplSetDefaultGamepadSettings ( fplGamepadSettings * gamepadSettings)
```

Resets the given gamepad settings container to default values.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | gamepadSettings | Reference to the target structure [fplGamepadSettings](fplGamepadSettings-Struct-Reference). |

> **Note:** This will not change any input settings! To change the actual settings you have to pass the entire
> 
> [fplSettings](fplSettings-Struct-Reference)
> container as an argument in
> 
> [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)
> .

<a name="ga0c7070651511b606097ba00b2d49d2a4"></a>
## fplSetDefaultInputSettings()

```c
fpl_common_api void fplSetDefaultInputSettings ( fplInputSettings * input)
```

Resets the given input settings container to default values.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | input | Reference to the target structure [fplInputSettings](fplInputSettings-Struct-Reference). |

> **Note:** This will not change any input settings! To change the actual settings you have to pass the entire
> 
> [fplSettings](fplSettings-Struct-Reference)
> container as an argument in
> 
> [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)
> .

> **See also:** [Input configuration](Input-configuration)

<a name="gac8ccc0c564c5f377fe8bc11de5a559f0"></a>
## fplSetDefaultSettings()

```c
fpl_common_api void fplSetDefaultSettings ( fplSettings * settings)
```

Resets the given settings container to default values for window, video, audio, etc.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | settings | Reference to the target structure [fplSettings](fplSettings-Struct-Reference). |

> **Note:** This will not change the active settings! To change the actual settings you have to pass this settings container as an argument in
> 
> [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)
> .

> **See also:** [Initialization with custom settings](Initialization-Release#section_category_initialization_with_settings)

<a name="gaf5abead0c2d9f7859647fb36ae0bb5da"></a>
## fplSetDefaultVideoSettings()

```c
fpl_common_api void fplSetDefaultVideoSettings ( fplVideoSettings * video)
```

Resets the given video settings to default values.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | video | Reference to the target structure [fplVideoSettings](fplVideoSettings-Struct-Reference). |

> **Note:** This will not change any video settings! To change the actual settings you have to pass the entire
> 
> [fplSettings](fplSettings-Struct-Reference)
> container as an argument in
> 
> [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)
> .

> **See also:** [Notes](Initialization-Overview#category_video_general_notes)

<a name="gaf25bec09ab291fed01f325ad04f33a75"></a>
## fplSetDefaultWindowSettings()

```c
fpl_common_api void fplSetDefaultWindowSettings ( fplWindowSettings * window)
```

Resets the given window settings container to default settings.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | window | Reference to the target structure [fplWindowSettings](fplWindowSettings-Struct-Reference). |

> **Note:** This will not change any window settings! To change the actual settings you have to pass the entire
> 
> [fplSettings](fplSettings-Struct-Reference)
> container as an argument in
> 
> [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)
> .

> **See also:** [Notes](Window-style-layout#section_category_window_style_notes)
