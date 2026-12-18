This category contains the types and functions for querying keyboard, mouse and gamepad information. [More...](#details)

### <a name="nested-classes"></a> Data Structures

| Type | Name |
|---|---|
| struct | [fplGamepadButton](fplGamepadButton-Struct-Reference)<br>A structure containing properties for a gamepad button (IsDown, etc.). [More...](fplGamepadButton-Struct-Reference#details) |
| struct | [fplGamepadData](fplGamepadData-Struct-Reference)<br>Backend-agnostic snapshot of raw device input that a [fplGamepadMapping](fplGamepadMapping-Struct-Reference) operates on. [More...](fplGamepadData-Struct-Reference#details) |
| struct | [fplGamepadEvent](fplGamepadEvent-Struct-Reference)<br>A structure containing gamepad event data (Type, Device, State, etc.). [More...](fplGamepadEvent-Struct-Reference#details) |
| struct | [fplGamepadInfo](fplGamepadInfo-Struct-Reference)<br>Read-only description of a controller passed to a [fpl_gamepad_mapping_resolver_callback](Settings-Configurations#ga48f84bbce02ab3aa1e3f9d9a6a8db571) at connect time. [More...](fplGamepadInfo-Struct-Reference#details) |
| struct | [fplGamepadInputBinding](fplGamepadInputBinding-Struct-Reference)<br>Describes the raw input source bound to one logical FPL gamepad button or axis slot. [More...](fplGamepadInputBinding-Struct-Reference#details) |
| struct | [fplGamepadMapping](fplGamepadMapping-Struct-Reference)<br>A complete mapping of raw device inputs onto FPL's logical gamepad layout. [More...](fplGamepadMapping-Struct-Reference#details) |
| struct | [fplGamepadState](fplGamepadState-Struct-Reference)<br>A structure containing the entire gamepad state, that defines a full gamepad state in XInput/XBox layout. [More...](fplGamepadState-Struct-Reference#details) |
| struct | [fplGamepadState::\[struct\].__unnamed0__.__unnamed0__](fplGamepadState-struct-unnamed0-unnamed0-Struct-Reference) |
| struct | [fplGamepadState::\[struct\].__unnamed0__.__unnamed0__.__unnamed0__.__unnamed0__](fplGamepadState-struct-unnamed0-unnamed0-unnamed0-unnamed0-Struct-Reference) |
| struct | [fplGamepadState::\[struct\].__unnamed0__.__unnamed0__.__unnamed0__.__unnamed1__](fplGamepadState-struct-unnamed0-unnamed0-unnamed0-unnamed1-Struct-Reference) |
| union | [fplGamepadState::\[union\].__unnamed0__](fplGamepadState-union-unnamed0-Union-Reference) |
| union | [fplGamepadState::\[union\].__unnamed0__.__unnamed0__.__unnamed0__](fplGamepadState-union-unnamed0-unnamed0-unnamed0-Union-Reference) |
| struct | [fplGamepadStates](fplGamepadStates-Struct-Reference)<br>A struct containing the full state for all gamepad devices. [More...](fplGamepadStates-Struct-Reference#details) |
| struct | [fplInputBackendSupport](fplInputBackendSupport-Struct-Reference)<br>Describes the capabilities of a single input backend. [More...](fplInputBackendSupport-Struct-Reference#details) |
| struct | [fplInputDevice](fplInputDevice-Struct-Reference)<br>Describes a single input device exposed by some backend. [More...](fplInputDevice-Struct-Reference#details) |
| union | [fplInputDevice::\[union\].state](fplInputDevice-union-state-Union-Reference) |
| struct | [fplInputDeviceGuid](fplInputDeviceGuid-Struct-Reference)<br>A 128-bit identifier uniquely identifying an input device across backends. [More...](fplInputDeviceGuid-Struct-Reference#details) |
| struct | [fplKeyboardState](fplKeyboardState-Struct-Reference)<br>A struct containing the full keyboard state. [More...](fplKeyboardState-Struct-Reference#details) |
| struct | [fplMouseState](fplMouseState-Struct-Reference)<br>A struct containing the full mouse state. [More...](fplMouseState-Struct-Reference#details) |

### <a name="define-members"></a> Macros

| Type | Name |
|---|---|
| #define | [FPL_GAMEPAD_BUTTON_COUNT](#gaffb41bf6fde10469a1e96f8a92b48b74)<br>Number of logical button slots stored in a [fplGamepadMapping](fplGamepadMapping-Struct-Reference) (matches [fplGamepadButtonType](#ga9c22becb588a1afe57d40a81b84fba05)). |
| #define | [FPL_GAMEPAD_DATA_MAX_AXES](#ga631e3f09b52956c6f5b33559de10b4da)<br>Maximum number of raw axes captured in a [fplGamepadData](fplGamepadData-Struct-Reference) snapshot. |
| #define | [FPL_GAMEPAD_DATA_MAX_BUTTONS](#ga22ba0f13879a482c097800e3b7172257)<br>Maximum number of raw buttons captured in a [fplGamepadData](fplGamepadData-Struct-Reference) snapshot. |
| #define | [FPL_GAMEPAD_DATA_MAX_HATS](#ga038142cd54049c4e856cd2ae51733d2f)<br>Maximum number of raw hats captured in a [fplGamepadData](fplGamepadData-Struct-Reference) snapshot. |
| #define | [FPL_GAMEPAD_GUID_SIZE](#gac21b3f6c51b38b3994dec53796d1ae29)<br>Defines the size of a game controller GUID in bytes. |
| #define | [FPL_MAX_GAMEPAD_STATE_COUNT](#ga3c74a476da8c8124dd47932496fc5432)<br>Max number of gamepad states. |
| #define | [FPL_MAX_INPUT_DEVICE_COUNT](#gab6fb6fdca43841baeff462ba1abbd7f1)<br>Maximum number of devices held by the input subsystem at once. |
| #define | [FPL_MAX_INPUT_DEVICE_NAME](#ga077c2d438fb8e27166383f209855f01c)<br>Maximum length of the [fplInputDevice](fplInputDevice-Struct-Reference) name field. |
| #define | [FPL_MAX_KEYBOARD_STATE_COUNT](#ga0f02fed2334fb1333ed7ab7777e15140)<br>[fplKeyboardModifierFlags](#gad7f0f4414347fab47a40664c04ad6b1f) operator overloads for C++. |

### <a name="typedef-members"></a> Typedefs

| Type | Name |
|---|---|
| typedef uint8_t | [fplGamepadGuid](#ga38835b8a9bc7915e37b5f7460fe738d5)\[[FPL_GAMEPAD_GUID_SIZE](#gac21b3f6c51b38b3994dec53796d1ae29)\]<br>A typedef that defines a 16-byte GUID used to identify a game controller. |
| typedef char | [fplGamepadName](#ga150e5a924eb3abf3b5dfed6f1ce623a4)\[[FPL_MAX_NAME_LENGTH](Constants#ga4cf691631ae5a1194af899af9a131918)\]<br>A typedef that defines the name of a game controller. |

### <a name="enum-members"></a> Enumerations

| Type | Name |
|---|---|
| enum | [fplButtonState](#ga6f21f0adeede3ae52f5191ce765afc0a) { [fplButtonState_Release](#gga6f21f0adeede3ae52f5191ce765afc0aa99a16a0b4e8f700f1d2100d13df454ae) , [fplButtonState_Press](#gga6f21f0adeede3ae52f5191ce765afc0aa1aa513ffa994272b77cd2118bda31035) , [fplButtonState_Repeat](#gga6f21f0adeede3ae52f5191ce765afc0aac7a79bac16ff894760be686cc2c6881a) }<br>An enumeration of button states. [More...](#ga6f21f0adeede3ae52f5191ce765afc0a) |
| enum | [fplGamepadAxisSign](#gaa3b1d35a99b2ecc4c4e482fb68799ddb) { [fplGamepadAxisSign_Full](#ggaa3b1d35a99b2ecc4c4e482fb68799ddba43935c50965c66e83fc6df779602779a) , [fplGamepadAxisSign_Positive](#ggaa3b1d35a99b2ecc4c4e482fb68799ddbaa9d07dd443cfa31a0f5544e0dfb9b8dd) , [fplGamepadAxisSign_Negative](#ggaa3b1d35a99b2ecc4c4e482fb68799ddbae1f3d633f99596cc770ae44de6d22bb5) }<br>Half-axis selector used when an axis source is bound with the SDL +/- prefixes. [More...](#gaa3b1d35a99b2ecc4c4e482fb68799ddb) |
| enum | [fplGamepadAxisType](#ga7c042cb9a30bb62302c3944ea2dbae45) { <br> [fplGamepadAxisType_LeftX](#gga7c042cb9a30bb62302c3944ea2dbae45adae30b34814bbe454414eabcdb0d627c) , [fplGamepadAxisType_LeftY](#gga7c042cb9a30bb62302c3944ea2dbae45a7ca13d260687b5bc8a2cca9381b7cd2f) , [fplGamepadAxisType_RightX](#gga7c042cb9a30bb62302c3944ea2dbae45ad99d462f899528e764dcbfc50e472a50) , [fplGamepadAxisType_RightY](#gga7c042cb9a30bb62302c3944ea2dbae45aa935a7eae38f20cb3718f92de6a28ea0) , <br> [fplGamepadAxisType_LeftTrigger](#gga7c042cb9a30bb62302c3944ea2dbae45a9363fc0cca171860a9f155d8dc5b317e) , [fplGamepadAxisType_RightTrigger](#gga7c042cb9a30bb62302c3944ea2dbae45a10b477423127f602d6b2bee65db59fa2) , [fplGamepadAxisType_Count](#gga7c042cb9a30bb62302c3944ea2dbae45a0a9dd5862e05e977223cdc8a5024404a) <br> }<br>Logical analog axis slots filled by a [fplGamepadMapping](fplGamepadMapping-Struct-Reference). [More...](#ga7c042cb9a30bb62302c3944ea2dbae45) |
| enum | [fplGamepadButtonType](#ga9c22becb588a1afe57d40a81b84fba05) { <br> [fplGamepadButtonType_DPadUp](#gga9c22becb588a1afe57d40a81b84fba05af9bdb013b205f01873adbf398c7ffb8e) , [fplGamepadButtonType_DPadRight](#gga9c22becb588a1afe57d40a81b84fba05a20ee06b8481ecc05ddd8f5d9001e3e95) , [fplGamepadButtonType_DPadDown](#gga9c22becb588a1afe57d40a81b84fba05a77134ddf0c83acdcf26a2462ccc71c75) , [fplGamepadButtonType_DPadLeft](#gga9c22becb588a1afe57d40a81b84fba05a9c9c308ac820f76a05d1a76684684e1d) , <br> [fplGamepadButtonType_ActionA](#gga9c22becb588a1afe57d40a81b84fba05a7e4ef9f77dfc624500441100d9db5c61) , [fplGamepadButtonType_ActionB](#gga9c22becb588a1afe57d40a81b84fba05ac4d8b0f8752c317791ee6b2997f3f594) , [fplGamepadButtonType_ActionX](#gga9c22becb588a1afe57d40a81b84fba05a8fb76c06d6b5ffa7e1b10a0c00598f58) , [fplGamepadButtonType_ActionY](#gga9c22becb588a1afe57d40a81b84fba05a1723f01c5c0edfddd5003686edce6a04) , <br> [fplGamepadButtonType_Start](#gga9c22becb588a1afe57d40a81b84fba05a25bc513f29a63b9041ca10769059dcd7) , [fplGamepadButtonType_Back](#gga9c22becb588a1afe57d40a81b84fba05a9aac3a7cc349e2b4c65ad449fc20e1b3) , [fplGamepadButtonType_LeftThumb](#gga9c22becb588a1afe57d40a81b84fba05a06b7dd04d1c1aa4010ad19fdfc8abbf8) , [fplGamepadButtonType_RightThumb](#gga9c22becb588a1afe57d40a81b84fba05a959caff82ede3d602cd1cad12efc1048) , <br> [fplGamepadButtonType_LeftShoulder](#gga9c22becb588a1afe57d40a81b84fba05a05174deab2e7d0d460f8e747ed08c51f) , [fplGamepadButtonType_RightShoulder](#gga9c22becb588a1afe57d40a81b84fba05a54f1e238f9e2cfe2028da32792a53aee) <br> }<br>An enumeration of gamepad buttons. [More...](#ga9c22becb588a1afe57d40a81b84fba05) |
| enum | [fplGamepadEventType](#gaa1c0b7da58c2ee4f065872d13b739013) { [fplGamepadEventType_None](#ggaa1c0b7da58c2ee4f065872d13b739013abc1312471dd114440909d22a41e115da) , [fplGamepadEventType_Connected](#ggaa1c0b7da58c2ee4f065872d13b739013a62e788ea24cc535326672f9f8b71faef) , [fplGamepadEventType_Disconnected](#ggaa1c0b7da58c2ee4f065872d13b739013a1be0fdcc6707636d2bbce588fa3ca0a8) , [fplGamepadEventType_StateChanged](#ggaa1c0b7da58c2ee4f065872d13b739013a1825e847a6668f5aa4bbad005d56710c) }<br>An enumeration of gamepad event types (Connected, Disconnected, StateChanged, etc.). [More...](#gaa1c0b7da58c2ee4f065872d13b739013) |
| enum | [fplGamepadInputType](#ga2696ac91c539fbe3eb1ae1d76a051e1c) { [fplGamepadInputType_None](#gga2696ac91c539fbe3eb1ae1d76a051e1caf6ad486021fb65bc60ece9b9f463b50e) , [fplGamepadInputType_Button](#gga2696ac91c539fbe3eb1ae1d76a051e1caed0eee3d7ad9120f2491747066f56164) , [fplGamepadInputType_Axis](#gga2696ac91c539fbe3eb1ae1d76a051e1caa49c75e3cc959b2bb6e196cc92ebd584) , [fplGamepadInputType_Hat](#gga2696ac91c539fbe3eb1ae1d76a051e1ca6ad15cd25bba6a73b00b46031a4bdbc3) }<br>Source kind referenced by a single [fplGamepadInputBinding](fplGamepadInputBinding-Struct-Reference). [More...](#ga2696ac91c539fbe3eb1ae1d76a051e1c) |
| enum | [fplGamepadPlatform](#gab78149cd0b0b0f83ad09e957b1d71bab) { <br> [fplGamepadPlatform_Unknown](#ggab78149cd0b0b0f83ad09e957b1d71babad1a8c605054474ad11b87d25ee6de040) , [fplGamepadPlatform_Windows](#ggab78149cd0b0b0f83ad09e957b1d71babadbbe23a4cf1777108e7226c08edef7e0) , [fplGamepadPlatform_Linux](#ggab78149cd0b0b0f83ad09e957b1d71babae4291774b6aa4bc01ca1b625ef4bfa2e) , [fplGamepadPlatform_MacOS](#ggab78149cd0b0b0f83ad09e957b1d71baba716601fb07cb091a1b145ced512d8b18) , <br> [fplGamepadPlatform_Android](#ggab78149cd0b0b0f83ad09e957b1d71baba0c78a29fecb25d02fbb439340376c938) , [fplGamepadPlatform_iOS](#ggab78149cd0b0b0f83ad09e957b1d71babafd20716fd8b3a404571cb795a597fe37) <br> }<br>Target platform tag of a [fplGamepadMapping](fplGamepadMapping-Struct-Reference) (mirrors the SDL platform: field). [More...](#gab78149cd0b0b0f83ad09e957b1d71bab) |
| enum | [fplInputConnectionState](#ga83004aa202e01b7466034fbe15b9fe81) { [fplInputConnectionState_Unknown](#gga83004aa202e01b7466034fbe15b9fe81a70466d21f58cfc1f77650f6f0b23bd92) , [fplInputConnectionState_Disconnected](#gga83004aa202e01b7466034fbe15b9fe81a1b4650e68df5ced1a02eac90c1c29350) , [fplInputConnectionState_Connected](#gga83004aa202e01b7466034fbe15b9fe81ab6c8a8aac973ddb60a43b6bdd9b45b33) }<br>InputDeviceFeatureFlags operator overloads for C++. [More...](#ga83004aa202e01b7466034fbe15b9fe81) |
| enum | [fplInputDeviceFeatureFlags](#ga59ef02235b792a9dcff14b3a0369525c) { [fplInputDeviceFeatureFlags_None](#gga59ef02235b792a9dcff14b3a0369525ca792eb059b6ae616df5c691c19fef8c73) , [fplInputDeviceFeatureFlags_Polling](#gga59ef02235b792a9dcff14b3a0369525ca7690fe413dcc3c33d4fdbdbadba56e3d) , [fplInputDeviceFeatureFlags_Events](#gga59ef02235b792a9dcff14b3a0369525ca5ba2e5b0eeb14102cccbd5ef8947d146) , [fplInputDeviceFeatureFlags_Hotplug](#gga59ef02235b792a9dcff14b3a0369525ca934d4a86518706e53c412f273c2c2e28) }<br>Bitmask describing the features a single [fplInputDevice](fplInputDevice-Struct-Reference) supports. [More...](#ga59ef02235b792a9dcff14b3a0369525c) |
| enum | [fplKey](#ga9185f280678f06dd64a5d6d675a35a73) { <br> [fplKey_None](#gga9185f280678f06dd64a5d6d675a35a73a975f4ffd2cf3b8790511f90a801454f9) , [fplKey_Backspace](#gga9185f280678f06dd64a5d6d675a35a73a770219054c4a3a8be096872aa8f912c9) , [fplKey_Tab](#gga9185f280678f06dd64a5d6d675a35a73a55ce5b626c300f64c6517677f58db1ea) , [fplKey_Clear](#gga9185f280678f06dd64a5d6d675a35a73a96ecfd0cba3219851582cd8f32df989c) , <br> [fplKey_Return](#gga9185f280678f06dd64a5d6d675a35a73a70bfba55e36a009fe1f338fc8d37668c) , [fplKey_Shift](#gga9185f280678f06dd64a5d6d675a35a73a25d2b39c6fca4f0c3f9d528a5d822aa9) , [fplKey_Control](#gga9185f280678f06dd64a5d6d675a35a73acba554e7626ad8461cecfdcf23793c9b) , [fplKey_Alt](#gga9185f280678f06dd64a5d6d675a35a73a68fdb5a51ffcaf15d95ec04bfc05dd09) , <br> [fplKey_Pause](#gga9185f280678f06dd64a5d6d675a35a73a8833c9c9f8112cc215d6962379f86a14) , [fplKey_CapsLock](#gga9185f280678f06dd64a5d6d675a35a73ade8df5395d39fc80f66a01e8f726a94a) , [fplKey_Escape](#gga9185f280678f06dd64a5d6d675a35a73abc3489aa66c065d3de201e4fc22ce16e) , [fplKey_Space](#gga9185f280678f06dd64a5d6d675a35a73a6fbeae6138daef2d994fac097433b072) , <br> [fplKey_PageUp](#gga9185f280678f06dd64a5d6d675a35a73af422d2e2da753437cea33b126eebad97) , [fplKey_PageDown](#gga9185f280678f06dd64a5d6d675a35a73a5e4a6fe895594ac1b70e8391ffa3967e) , [fplKey_End](#gga9185f280678f06dd64a5d6d675a35a73a28822e572697f4e80f38b3a1f0ee7f3e) , [fplKey_Home](#gga9185f280678f06dd64a5d6d675a35a73a52c551399e16569f672b020947abe776) , <br> [fplKey_Left](#gga9185f280678f06dd64a5d6d675a35a73a16edfe1194c2f853bf94960af7084eb1) , [fplKey_Up](#gga9185f280678f06dd64a5d6d675a35a73aa0e049d9346e06c609e9e345c1395831) , [fplKey_Right](#gga9185f280678f06dd64a5d6d675a35a73a7f90af6be3eff1217f91250a301fe2b1) , [fplKey_Down](#gga9185f280678f06dd64a5d6d675a35a73ad7843531de0c77e73fa851ffeb632b57) , <br> [fplKey_Select](#gga9185f280678f06dd64a5d6d675a35a73a4461023ab290933124086f1fa6a64408) , [fplKey_Print](#gga9185f280678f06dd64a5d6d675a35a73ab9095b8d2b4740686a14a2186bd4b2c7) , [fplKey_Execute](#gga9185f280678f06dd64a5d6d675a35a73acfcd36a7e2a0874bbdead3864e5fc0d6) , [fplKey_Snapshot](#gga9185f280678f06dd64a5d6d675a35a73aca99e36dbdf4ca98c40a09ea448282dc) , <br> [fplKey_Insert](#gga9185f280678f06dd64a5d6d675a35a73a6bff97af6af5125dede4593748dbf411) , [fplKey_Delete](#gga9185f280678f06dd64a5d6d675a35a73acb4d98754d1e2bc30628c6f11500b8ff) , [fplKey_Help](#gga9185f280678f06dd64a5d6d675a35a73adc822f2d156a8a1196052cfa91885c6e) , [fplKey_0](#gga9185f280678f06dd64a5d6d675a35a73a0e5d15923b9d1b99f97b44830f83423c) , <br> [fplKey_1](#gga9185f280678f06dd64a5d6d675a35a73a5505fba90a02b2b0c948186ae8711af9) , [fplKey_2](#gga9185f280678f06dd64a5d6d675a35a73a5df1cab52bbd704bf0fa7bbb20a674c6) , [fplKey_3](#gga9185f280678f06dd64a5d6d675a35a73acabe2ded263df94b25be3c85a48a3e01) , [fplKey_4](#gga9185f280678f06dd64a5d6d675a35a73adcbd3d0be21c4fa2843288fbd710b217) , <br> [fplKey_5](#gga9185f280678f06dd64a5d6d675a35a73aad0247f6595cb542036173068f605681) , [fplKey_6](#gga9185f280678f06dd64a5d6d675a35a73a735a5a001674996dfe44aa0633d9b602) , [fplKey_7](#gga9185f280678f06dd64a5d6d675a35a73abe20fc111280e27e96aeafc5b72da544) , [fplKey_8](#gga9185f280678f06dd64a5d6d675a35a73aac729482093cb7064281e5dc621c0c4d) , <br> [fplKey_9](#gga9185f280678f06dd64a5d6d675a35a73a165956d528804063a286ee72b561ba09) , [fplKey_A](#gga9185f280678f06dd64a5d6d675a35a73a807b803a96e4dd1d281762e8f6920fca) , [fplKey_B](#gga9185f280678f06dd64a5d6d675a35a73a11fb617fd1dc82a4ea18d712b51777fd) , [fplKey_C](#gga9185f280678f06dd64a5d6d675a35a73abefa7bee1cb4d912b81260673bd68396) , <br> [fplKey_D](#gga9185f280678f06dd64a5d6d675a35a73aa6db1b33555b6eec478f269cfd096e8a) , [fplKey_E](#gga9185f280678f06dd64a5d6d675a35a73a1ec90be5b8cb18896cbf44fb7bee0a3f) , [fplKey_F](#gga9185f280678f06dd64a5d6d675a35a73a8d7f1744b0ed9595aedfead38e5e2327) , [fplKey_G](#gga9185f280678f06dd64a5d6d675a35a73aafd293a57c726af79c065809d0fae351) , <br> [fplKey_H](#gga9185f280678f06dd64a5d6d675a35a73ab4d553b5e0906173daeebaee7f2f2cc5) , [fplKey_I](#gga9185f280678f06dd64a5d6d675a35a73a429cb28bd47fb68c20d74eeb6fd3c96b) , [fplKey_J](#gga9185f280678f06dd64a5d6d675a35a73a3d97dcffe3bd28a4f78b4e319701afce) , [fplKey_K](#gga9185f280678f06dd64a5d6d675a35a73aa9911c15f079d3736c4ab53b39e8b857) , <br> [fplKey_L](#gga9185f280678f06dd64a5d6d675a35a73a03120786d5d04a3be471184dc37d6b27) , [fplKey_M](#gga9185f280678f06dd64a5d6d675a35a73a8f69683e5492800f89d9c7b1d4706a8c) , [fplKey_N](#gga9185f280678f06dd64a5d6d675a35a73ae411abffc58238c8f2f61340cfc4da17) , [fplKey_O](#gga9185f280678f06dd64a5d6d675a35a73adada549eebe214f48cbd5f4cd2d051ff) , <br> [fplKey_P](#gga9185f280678f06dd64a5d6d675a35a73af2bc472bc4a9ae9a109d7945920349c9) , [fplKey_Q](#gga9185f280678f06dd64a5d6d675a35a73a1d4e2908a1f61d06b4e8d933f728d188) , [fplKey_R](#gga9185f280678f06dd64a5d6d675a35a73a6c3dd5597d425cb20ab06b622656769e) , [fplKey_S](#gga9185f280678f06dd64a5d6d675a35a73a2777a8461443ca8ea71dfc9e5013c1d7) , <br> [fplKey_T](#gga9185f280678f06dd64a5d6d675a35a73a499d63b900169a211d8ad34c823e2552) , [fplKey_U](#gga9185f280678f06dd64a5d6d675a35a73a9a176ed096b26541ffde42189f23137d) , [fplKey_V](#gga9185f280678f06dd64a5d6d675a35a73af3d37d48491f3f39bd73a8c7883a25e7) , [fplKey_W](#gga9185f280678f06dd64a5d6d675a35a73ade7051f04b4a90f11c80cc7f9198087d) , <br> [fplKey_X](#gga9185f280678f06dd64a5d6d675a35a73a104702a4b0445c7679c24ae0d96fae57) , [fplKey_Y](#gga9185f280678f06dd64a5d6d675a35a73aaecb7c4680aa440a0c3ba68b7ebcfbf7) , [fplKey_Z](#gga9185f280678f06dd64a5d6d675a35a73aba10015550427f0521a65a935e1b32d9) , [fplKey_LeftSuper](#gga9185f280678f06dd64a5d6d675a35a73a1f6d66c9670c72d11e2c067773f98074) , <br> [fplKey_RightSuper](#gga9185f280678f06dd64a5d6d675a35a73a37d04ecbb3228e2d81eea3f93acc04e4) , [fplKey_Apps](#gga9185f280678f06dd64a5d6d675a35a73a07a01078a97276a01404c99f8e53a3d4) , [fplKey_Sleep](#gga9185f280678f06dd64a5d6d675a35a73a8b4387b1fa9f954e5111130ff8b34414) , [fplKey_NumPad0](#gga9185f280678f06dd64a5d6d675a35a73a0fc301dc98dd44212645fe6c04466994) , <br> [fplKey_NumPad1](#gga9185f280678f06dd64a5d6d675a35a73acd1db19074b4b0581f01d2eadcb2ea33) , [fplKey_NumPad2](#gga9185f280678f06dd64a5d6d675a35a73a554205fdb098c8c1b455033a29a47a25) , [fplKey_NumPad3](#gga9185f280678f06dd64a5d6d675a35a73a951a91b4cb2899eb5a2aac0ef2f49c6c) , [fplKey_NumPad4](#gga9185f280678f06dd64a5d6d675a35a73a00d58c9eee3198942b6bfb8653995fa9) , <br> [fplKey_NumPad5](#gga9185f280678f06dd64a5d6d675a35a73a8c7eb9b9640017d2d0367edbf7d2c369) , [fplKey_NumPad6](#gga9185f280678f06dd64a5d6d675a35a73a19266d80cee2e6805518a89e289e5c36) , [fplKey_NumPad7](#gga9185f280678f06dd64a5d6d675a35a73a4a9da21de93012fe9aa8e360c6b254fb) , [fplKey_NumPad8](#gga9185f280678f06dd64a5d6d675a35a73a9495f107f2f025af55fed9b213c8caf4) , <br> [fplKey_NumPad9](#gga9185f280678f06dd64a5d6d675a35a73ad181b73d320f6c9abbfaa7aa2a9f28dd) , [fplKey_Multiply](#gga9185f280678f06dd64a5d6d675a35a73a2ea8a5c1498f4683bf66073b1d543ff0) , [fplKey_Add](#gga9185f280678f06dd64a5d6d675a35a73a2a8070720f461e9d63a7ede7a666bb56) , [fplKey_Separator](#gga9185f280678f06dd64a5d6d675a35a73ad5d7aa6296ca78facc90d6a0a8a7a9e9) , <br> [fplKey_Substract](#gga9185f280678f06dd64a5d6d675a35a73a4349bc66ee9685172fe025240f6b8f65) , [fplKey_Decimal](#gga9185f280678f06dd64a5d6d675a35a73a21de3a5cb01d8f1c7da1ba4b11bca2b7) , [fplKey_Divide](#gga9185f280678f06dd64a5d6d675a35a73a5a77f6d5652e92cd5f3d48799e583e6c) , [fplKey_F1](#gga9185f280678f06dd64a5d6d675a35a73a1bd1c5f8131c3c90cf3ceab5ef8f030e) , <br> [fplKey_F2](#gga9185f280678f06dd64a5d6d675a35a73aa4e8719d8c00089b06d15ee80061a5be) , [fplKey_F3](#gga9185f280678f06dd64a5d6d675a35a73aedfa5fb77f8e0d3380ba10c87f2f77b5) , [fplKey_F4](#gga9185f280678f06dd64a5d6d675a35a73ae031642593222c20cca3e964ce0c41fe) , [fplKey_F5](#gga9185f280678f06dd64a5d6d675a35a73aca8d10e48c0d1cb095c8d55e292dcab7) , <br> [fplKey_F6](#gga9185f280678f06dd64a5d6d675a35a73a49fa424d4cb19b9cea98a51ac2c69e78) , [fplKey_F7](#gga9185f280678f06dd64a5d6d675a35a73a530db352018ec2fe21c1084908d4ee1a) , [fplKey_F8](#gga9185f280678f06dd64a5d6d675a35a73a5ad752e8d966cec6ce05b05935bd1c5a) , [fplKey_F9](#gga9185f280678f06dd64a5d6d675a35a73a7360ac9759bd47c36c9ed0fef000cb45) , <br> [fplKey_F10](#gga9185f280678f06dd64a5d6d675a35a73a67f6b6788e63fbf10c0f6b60eeb0fa24) , [fplKey_F11](#gga9185f280678f06dd64a5d6d675a35a73a9add3d07280e24836c37da456d9c9257) , [fplKey_F12](#gga9185f280678f06dd64a5d6d675a35a73a37d1b526ada7484686a2e7df88056c91) , [fplKey_F13](#gga9185f280678f06dd64a5d6d675a35a73aae98fecb3a8f865471be479cb6f77054) , <br> [fplKey_F14](#gga9185f280678f06dd64a5d6d675a35a73a39a49129a5814102bc8e2fb26b4e0426) , [fplKey_F15](#gga9185f280678f06dd64a5d6d675a35a73ac0ff8949ff0c0741191c501149560a38) , [fplKey_F16](#gga9185f280678f06dd64a5d6d675a35a73a8fb5714773a9623d87eb45b6b749607a) , [fplKey_F17](#gga9185f280678f06dd64a5d6d675a35a73aca9ca8fdcf96a5e286655a44ba0969ca) , <br> [fplKey_F18](#gga9185f280678f06dd64a5d6d675a35a73a241316963f6f7e4631ab2d4195aecb19) , [fplKey_F19](#gga9185f280678f06dd64a5d6d675a35a73a472a54bfe67ed730f3d2819a75fea90c) , [fplKey_F20](#gga9185f280678f06dd64a5d6d675a35a73a8db4b753e020bc6974a089cbc87d7e23) , [fplKey_F21](#gga9185f280678f06dd64a5d6d675a35a73a8d5cbe64273442df14271c8a7c3c2814) , <br> [fplKey_F22](#gga9185f280678f06dd64a5d6d675a35a73ac1be9daba5bad3566539ade343fd0c3d) , [fplKey_F23](#gga9185f280678f06dd64a5d6d675a35a73a2bf3c860fe60914e6a2ea88cc537174d) , [fplKey_F24](#gga9185f280678f06dd64a5d6d675a35a73aad3ea3a872591d2fff552ec19afa6a59) , [fplKey_NumLock](#gga9185f280678f06dd64a5d6d675a35a73a29f16208a8f77704952267d1177235ed) , <br> [fplKey_Scroll](#gga9185f280678f06dd64a5d6d675a35a73acf7ec1515b55884fa92cf809719adc8e) , [fplKey_LeftShift](#gga9185f280678f06dd64a5d6d675a35a73acf6aa2f25f025462010802aa889e5c74) , [fplKey_RightShift](#gga9185f280678f06dd64a5d6d675a35a73af3862ebeb33f92943c72d394d2daa799) , [fplKey_LeftControl](#gga9185f280678f06dd64a5d6d675a35a73a807ff3a11778835b22a5e167c0507a25) , <br> [fplKey_RightControl](#gga9185f280678f06dd64a5d6d675a35a73a9dbfc897b0e9020b7dfb745abdae44ab) , [fplKey_LeftAlt](#gga9185f280678f06dd64a5d6d675a35a73a222993cdec74aeb7e713af9b6aa1ab00) , [fplKey_RightAlt](#gga9185f280678f06dd64a5d6d675a35a73a0770c1b42f8487adf91d57ae93fe92c2) , [fplKey_VolumeMute](#gga9185f280678f06dd64a5d6d675a35a73afa9c9c56f611c27d761d61c2a8a6a094) , <br> [fplKey_VolumeDown](#gga9185f280678f06dd64a5d6d675a35a73ab10012ec2cd13a63f867cf8de746b4a1) , [fplKey_VolumeUp](#gga9185f280678f06dd64a5d6d675a35a73a605fc1155bb03d0e3df19aa56763091c) , [fplKey_MediaNextTrack](#gga9185f280678f06dd64a5d6d675a35a73a806edd78d27c228603408be5260f040c) , [fplKey_MediaPrevTrack](#gga9185f280678f06dd64a5d6d675a35a73a3fa305c7b4d06e6358045e24315279fa) , <br> [fplKey_MediaStop](#gga9185f280678f06dd64a5d6d675a35a73a3856639d3ba23c243c55b8ba6a27478e) , [fplKey_MediaPlayPause](#gga9185f280678f06dd64a5d6d675a35a73a2b11b910712cbcd1f03cdbc8b3c0b50c) , [fplKey_Oem1](#gga9185f280678f06dd64a5d6d675a35a73a86ee1b3c7c818935a6c6915dfb4a4d8a) , [fplKey_OemPlus](#gga9185f280678f06dd64a5d6d675a35a73a5ba5b4e42891645ccf3664960323d457) , <br> [fplKey_OemComma](#gga9185f280678f06dd64a5d6d675a35a73aeffb978cdb08ce668309720b4fcbee32) , [fplKey_OemMinus](#gga9185f280678f06dd64a5d6d675a35a73a7c95c13bf08c3a6cadbed2ae468837cd) , [fplKey_OemPeriod](#gga9185f280678f06dd64a5d6d675a35a73a8a6a14063db51781a9e43a722cebac16) , [fplKey_Oem2](#gga9185f280678f06dd64a5d6d675a35a73af74d497fde6882f40a60f4e4c653a0eb) , <br> [fplKey_Oem3](#gga9185f280678f06dd64a5d6d675a35a73a01632612743d6ecb37c1f98f9b21cc21) , [fplKey_Oem4](#gga9185f280678f06dd64a5d6d675a35a73a11c0fbb1d3fc8a3b3845e83719deeb0d) , [fplKey_Oem5](#gga9185f280678f06dd64a5d6d675a35a73a1e8356bc0d3582762061bdc745670cb0) , [fplKey_Oem6](#gga9185f280678f06dd64a5d6d675a35a73adc57011a6640874f2418936d41143068) , <br> [fplKey_Oem7](#gga9185f280678f06dd64a5d6d675a35a73a39ae517d665b3f5223eb5089f5fef138) , [fplKey_Oem8](#gga9185f280678f06dd64a5d6d675a35a73a73403f6c0d477561ac981d518d2b7426) , [fplKey_Last](#gga9185f280678f06dd64a5d6d675a35a73ac18cdd873a1c8e688b3f8f1dc5969230) , [fplKey_First](#gga9185f280678f06dd64a5d6d675a35a73ac05e587bea4acfa2be1c8d166143e34e) <br> }<br>An enumeration of mapped keys (Based on MS Virtual-Key-Codes, mostly directly mapped from ASCII). [More...](#ga9185f280678f06dd64a5d6d675a35a73) |
| enum | [fplKeyboardModifierFlags](#gad7f0f4414347fab47a40664c04ad6b1f) { <br> [fplKeyboardModifierFlags_None](#ggad7f0f4414347fab47a40664c04ad6b1fa5ba89ec4529bff6e260270988570646b) , [fplKeyboardModifierFlags_LAlt](#ggad7f0f4414347fab47a40664c04ad6b1fa27e23992edf2cc653efaeafff63e5dd4) , [fplKeyboardModifierFlags_RAlt](#ggad7f0f4414347fab47a40664c04ad6b1fa1651e7b9cba510a91e234eee806e31dc) , [fplKeyboardModifierFlags_LCtrl](#ggad7f0f4414347fab47a40664c04ad6b1fae41e1e2776debce9590fc2471b8dd97a) , <br> [fplKeyboardModifierFlags_RCtrl](#ggad7f0f4414347fab47a40664c04ad6b1fa87d6ddda67a213ab78eed0fef9af5972) , [fplKeyboardModifierFlags_LShift](#ggad7f0f4414347fab47a40664c04ad6b1fa8e7995d5c91c5b79d4ee90a1e3bb73e5) , [fplKeyboardModifierFlags_RShift](#ggad7f0f4414347fab47a40664c04ad6b1fa9a08767ddad969ae36aa21668a8b4ffd) , [fplKeyboardModifierFlags_LSuper](#ggad7f0f4414347fab47a40664c04ad6b1fab86ad0f3b75d36c18fbff54afacd607e) , <br> [fplKeyboardModifierFlags_RSuper](#ggad7f0f4414347fab47a40664c04ad6b1fac2a384f1ef0d4a9ceef788e37dfd866c) , [fplKeyboardModifierFlags_CapsLock](#ggad7f0f4414347fab47a40664c04ad6b1fada5cc5d2922f708ff6b19eab78d12eb4) , [fplKeyboardModifierFlags_NumLock](#ggad7f0f4414347fab47a40664c04ad6b1fa71ad59175bbb51afe960e3f2152298d5) , [fplKeyboardModifierFlags_ScrollLock](#ggad7f0f4414347fab47a40664c04ad6b1fa8eefeb97ac1f44a4d196c7fa542907a8) <br> }<br>An enumeration of keyboard modifier flags. [More...](#gad7f0f4414347fab47a40664c04ad6b1f) |
| enum | [fplMouseButtonType](#gaa049d283866709b2444033d301d52adb) { <br> [fplMouseButtonType_None](#ggaa049d283866709b2444033d301d52adbaf6a85f4d5885cff0e63cccfb8f09e7ea) , [fplMouseButtonType_Left](#ggaa049d283866709b2444033d301d52adbaaf45872623cad6572bb50d4b4acce2fa) , [fplMouseButtonType_Right](#ggaa049d283866709b2444033d301d52adba86c69eefd23369a743dc17634eb019fa) , [fplMouseButtonType_Middle](#ggaa049d283866709b2444033d301d52adba235bd86d04f89a868d10e654a71af035) , <br> [fplMouseButtonType_X1](#ggaa049d283866709b2444033d301d52adbacc3631aa8b4d6b059a7aa6ecd8f99233) , [fplMouseButtonType_X2](#ggaa049d283866709b2444033d301d52adba61bf1c1e2ec79166a265311b718a5a66) , [fplMouseButtonType_MaxCount](#ggaa049d283866709b2444033d301d52adba7aadd65c36b6626ff7b3fa801d93b058) <br> }<br>An enumeration of mouse button types (Left, Right, etc.). [More...](#gaa049d283866709b2444033d301d52adb) |

### <a name="func-members"></a> Functions

| Type | Name |
|---|---|
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplFindInputDevice](#ga5ddf5a0af23414f3234210b78a3348e8) (const [fplInputDeviceGuid](fplInputDeviceGuid-Struct-Reference) \*guid, [fplInputDevice](fplInputDevice-Struct-Reference) \*outDevice)<br>Looks up a single device by its GUID. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplGamepadMappingApply](#gab5f976191089264ff22a80404bb6e7b5) (const [fplGamepadMapping](fplGamepadMapping-Struct-Reference) \*mapping, const [fplGamepadData](fplGamepadData-Struct-Reference) \*input, [fplGamepadState](fplGamepadState-Struct-Reference) \*outState)<br>Applies a [fplGamepadMapping](fplGamepadMapping-Struct-Reference) over a raw device snapshot and writes the result into `outState`. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplGamepadMappingApplyDefault](#ga3fac7cd42d1c3fdd44be682057471200) (const [fplGamepadData](fplGamepadData-Struct-Reference) \*input, [fplGamepadState](fplGamepadState-Struct-Reference) \*outState)<br>Applies the built-in default convention to a raw device snapshot when no mapping is installed. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplGetGamepadDevices](#ga6790cc9d780709ee1067b42549aa0bcc) ([fplInputDevice](fplInputDevice-Struct-Reference) \*outDevices, const uint32_t maxDevices)<br>Convenience wrapper that returns devices with [fplInputSourceType_Gamepad](Settings-Configurations#gga21669fd84cb010b7a08385106ca6d2d0a634c5851d67be95635e98193f1688e93). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplGetInputBackendSupport](#gaa977aee50d8dc6d587446d4a1e1ac0aa) ([fplInputBackendSupport](fplInputBackendSupport-Struct-Reference) \*outSupports, const uint32_t maxCount)<br>Writes capabilities of all known input backends into `outSupports`. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplGetInputBackendSupportByType](#gad4fe1de078fb8ce3f9ebf5c135cbafba) (const [fplInputBackendType](Settings-Configurations#gac79f2e90e55071ee79ac90fe8e4cf849) type, [fplInputBackendSupport](fplInputBackendSupport-Struct-Reference) \*outSupport)<br>Looks up the support descriptor for a single backend type. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplGetInputDevices](#gad19cbacdb9b0718caabdeac505703cee) (const [fplInputSourceType](Settings-Configurations#ga21669fd84cb010b7a08385106ca6d2d0) sourceFilter, [fplInputDevice](fplInputDevice-Struct-Reference) \*outDevices, const uint32_t maxDevices)<br>Enumerates all input devices currently known to the input subsystem. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplGetKeyboardDevices](#gaf70109b7cad0f2ce59f33edb78c0ef41) ([fplInputDevice](fplInputDevice-Struct-Reference) \*outDevices, const uint32_t maxDevices)<br>Convenience wrapper that returns devices with [fplInputSourceType_Keyboard](Settings-Configurations#gga21669fd84cb010b7a08385106ca6d2d0a5183927096ec1552ed3e2822fccd1db2). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) uint32_t | [fplGetMouseDevices](#gaccfba437722b033ff1bfdaae3ecf6ace) ([fplInputDevice](fplInputDevice-Struct-Reference) \*outDevices, const uint32_t maxDevices)<br>Convenience wrapper that returns devices with [fplInputSourceType_Mouse](Settings-Configurations#gga21669fd84cb010b7a08385106ca6d2d0a5e866a7e90511bb9cef59b023b9cd96e). |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) const char \* | [fplKeyGetName](#ga10c2a18507af9329ca9c8fa00a097e00) (const [fplKey](#ga9185f280678f06dd64a5d6d675a35a73) key)<br>Gets the string representation of the given key. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplPollGamepadStates](#ga1bc15798e3128e01cdcf09d0f1f0d567) ([fplGamepadStates](fplGamepadStates-Struct-Reference) \*outStates)<br>Polls the current gamepad states and writes it out into the output structure. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplPollKeyboardState](#ga851f0ff6e1d610720448215ab8214415) ([fplKeyboardState](fplKeyboardState-Struct-Reference) \*outState)<br>Polls the current keyboard state and writes it out into the output structure. |
| [fpl_platform_api](Storage-class-identifiers#gaa8f306dc44b7fa9ce8937e3c059483e0) bool | [fplPollMouseState](#ga40c1f514d32cd8738da11c44e77f4710) ([fplMouseState](fplMouseState-Struct-Reference) \*outState)<br>Polls the current mouse state and writes it out into the output structure. |
| [fpl_common_api](Storage-class-identifiers#gae9bde9249f833eb6612a18d8a86e0da2) bool | [fplUpdateInputDevices](#gadd1d5c8312f46b8f17cc514d86755cc3) (void)<br>Refreshes the input subsystem's device list and processes pending hotplug events. |

<a name="details"></a>
## Detailed Description

This category contains the types and functions for querying keyboard, mouse and gamepad information.

<a name="doc-define-members"></a>
## Macro Definition Documentation

<a name="gaffb41bf6fde10469a1e96f8a92b48b74"></a>
## FPL_GAMEPAD_BUTTON_COUNT

```c
#define FPL_GAMEPAD_BUTTON_COUNT
```

Number of logical button slots stored in a [fplGamepadMapping](fplGamepadMapping-Struct-Reference) (matches [fplGamepadButtonType](#ga9c22becb588a1afe57d40a81b84fba05)).

Definition at line [10592](final-platform-layer-h#l10592) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga631e3f09b52956c6f5b33559de10b4da"></a>
## FPL_GAMEPAD_DATA_MAX_AXES

```c
#define FPL_GAMEPAD_DATA_MAX_AXES
```

Maximum number of raw axes captured in a [fplGamepadData](fplGamepadData-Struct-Reference) snapshot.

Definition at line [10610](final-platform-layer-h#l10610) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga22ba0f13879a482c097800e3b7172257"></a>
## FPL_GAMEPAD_DATA_MAX_BUTTONS

```c
#define FPL_GAMEPAD_DATA_MAX_BUTTONS
```

Maximum number of raw buttons captured in a [fplGamepadData](fplGamepadData-Struct-Reference) snapshot.

Definition at line [10612](final-platform-layer-h#l10612) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga038142cd54049c4e856cd2ae51733d2f"></a>
## FPL_GAMEPAD_DATA_MAX_HATS

```c
#define FPL_GAMEPAD_DATA_MAX_HATS
```

Maximum number of raw hats captured in a [fplGamepadData](fplGamepadData-Struct-Reference) snapshot.

Definition at line [10614](final-platform-layer-h#l10614) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gac21b3f6c51b38b3994dec53796d1ae29"></a>
## FPL_GAMEPAD_GUID_SIZE

```c
#define FPL_GAMEPAD_GUID_SIZE
```

Defines the size of a game controller GUID in bytes.

Definition at line [10313](final-platform-layer-h#l10313) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga3c74a476da8c8124dd47932496fc5432"></a>
## FPL_MAX_GAMEPAD_STATE_COUNT

```c
#define FPL_MAX_GAMEPAD_STATE_COUNT
```

Max number of gamepad states.

Definition at line [10486](final-platform-layer-h#l10486) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gab6fb6fdca43841baeff462ba1abbd7f1"></a>
## FPL_MAX_INPUT_DEVICE_COUNT

```c
#define FPL_MAX_INPUT_DEVICE_COUNT
```

Maximum number of devices held by the input subsystem at once.

Definition at line [10684](final-platform-layer-h#l10684) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga077c2d438fb8e27166383f209855f01c"></a>
## FPL_MAX_INPUT_DEVICE_NAME

```c
#define FPL_MAX_INPUT_DEVICE_NAME
```

Maximum length of the [fplInputDevice](fplInputDevice-Struct-Reference) name field.

Definition at line [10681](final-platform-layer-h#l10681) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga0f02fed2334fb1333ed7ab7777e15140"></a>
## FPL_MAX_KEYBOARD_STATE_COUNT

```c
#define FPL_MAX_KEYBOARD_STATE_COUNT
```

[fplKeyboardModifierFlags](#gad7f0f4414347fab47a40664c04ad6b1f) operator overloads for C++.

Max number of keyboard states.

Definition at line [10234](final-platform-layer-h#l10234) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-typedef-members"></a>
## Typedef Documentation

<a name="ga38835b8a9bc7915e37b5f7460fe738d5"></a>
## fplGamepadGuid

```c
typedef uint8_t fplGamepadGuid[FPL_GAMEPAD_GUID_SIZE]
```

A typedef that defines a 16-byte GUID used to identify a game controller.

Definition at line [10319](final-platform-layer-h#l10319) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga150e5a924eb3abf3b5dfed6f1ce623a4"></a>
## fplGamepadName

```c
typedef char fplGamepadName[FPL_MAX_NAME_LENGTH]
```

A typedef that defines the name of a game controller.

Definition at line [10307](final-platform-layer-h#l10307) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-enum-members"></a>
## Enumeration Type Documentation

<a name="ga6f21f0adeede3ae52f5191ce765afc0a"></a>
## fplButtonState

```c
enum fplButtonState
```

An enumeration of button states.

| Name | Description |
|---|---|
| <a name="gga6f21f0adeede3ae52f5191ce765afc0aa99a16a0b4e8f700f1d2100d13df454ae"></a>fplButtonState_Release | Key released. |
| <a name="gga6f21f0adeede3ae52f5191ce765afc0aa1aa513ffa994272b77cd2118bda31035"></a>fplButtonState_Press | Key pressed. |
| <a name="gga6f21f0adeede3ae52f5191ce765afc0aac7a79bac16ff894760be686cc2c6881a"></a>fplButtonState_Repeat | Key is held down. |

Definition at line [9851](final-platform-layer-h#l09851) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaa3b1d35a99b2ecc4c4e482fb68799ddb"></a>
## fplGamepadAxisSign

```c
enum fplGamepadAxisSign
```

Half-axis selector used when an axis source is bound with the SDL +/- prefixes.

| Name | Description |
|---|---|
| <a name="ggaa3b1d35a99b2ecc4c4e482fb68799ddba43935c50965c66e83fc6df779602779a"></a>fplGamepadAxisSign_Full | Use the full axis range (-1 .. +1). |
| <a name="ggaa3b1d35a99b2ecc4c4e482fb68799ddbaa9d07dd443cfa31a0f5544e0dfb9b8dd"></a>fplGamepadAxisSign_Positive | Only the positive half (+aN form). Output is remapped to 0 .. 1. |
| <a name="ggaa3b1d35a99b2ecc4c4e482fb68799ddbae1f3d633f99596cc770ae44de6d22bb5"></a>fplGamepadAxisSign_Negative | Only the negative half (-aN form). Output is remapped to 0 .. 1. |

Definition at line [10525](final-platform-layer-h#l10525) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga7c042cb9a30bb62302c3944ea2dbae45"></a>
## fplGamepadAxisType

```c
enum fplGamepadAxisType
```

Logical analog axis slots filled by a [fplGamepadMapping](fplGamepadMapping-Struct-Reference).

| Name | Description |
|---|---|
| <a name="gga7c042cb9a30bb62302c3944ea2dbae45adae30b34814bbe454414eabcdb0d627c"></a>fplGamepadAxisType_LeftX | Left thumb stick X. |
| <a name="gga7c042cb9a30bb62302c3944ea2dbae45a7ca13d260687b5bc8a2cca9381b7cd2f"></a>fplGamepadAxisType_LeftY | Left thumb stick Y. |
| <a name="gga7c042cb9a30bb62302c3944ea2dbae45ad99d462f899528e764dcbfc50e472a50"></a>fplGamepadAxisType_RightX | Right thumb stick X. |
| <a name="gga7c042cb9a30bb62302c3944ea2dbae45aa935a7eae38f20cb3718f92de6a28ea0"></a>fplGamepadAxisType_RightY | Right thumb stick Y. |
| <a name="gga7c042cb9a30bb62302c3944ea2dbae45a9363fc0cca171860a9f155d8dc5b317e"></a>fplGamepadAxisType_LeftTrigger | Left trigger (0 .. 1). |
| <a name="gga7c042cb9a30bb62302c3944ea2dbae45a10b477423127f602d6b2bee65db59fa2"></a>fplGamepadAxisType_RightTrigger | Right trigger (0 .. 1). |
| <a name="gga7c042cb9a30bb62302c3944ea2dbae45a0a9dd5862e05e977223cdc8a5024404a"></a>fplGamepadAxisType_Count | Number of logical axis slots. |

Definition at line [10555](final-platform-layer-h#l10555) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga9c22becb588a1afe57d40a81b84fba05"></a>
## fplGamepadButtonType

```c
enum fplGamepadButtonType
```

An enumeration of gamepad buttons.

| Name | Description |
|---|---|
| <a name="gga9c22becb588a1afe57d40a81b84fba05af9bdb013b205f01873adbf398c7ffb8e"></a>fplGamepadButtonType_DPadUp | DPad up. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05a20ee06b8481ecc05ddd8f5d9001e3e95"></a>fplGamepadButtonType_DPadRight | DPad right. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05a77134ddf0c83acdcf26a2462ccc71c75"></a>fplGamepadButtonType_DPadDown | DPad down. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05a9c9c308ac820f76a05d1a76684684e1d"></a>fplGamepadButtonType_DPadLeft | DPad left. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05a7e4ef9f77dfc624500441100d9db5c61"></a>fplGamepadButtonType_ActionA | Action-A. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05ac4d8b0f8752c317791ee6b2997f3f594"></a>fplGamepadButtonType_ActionB | Action-B. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05a8fb76c06d6b5ffa7e1b10a0c00598f58"></a>fplGamepadButtonType_ActionX | Action-X. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05a1723f01c5c0edfddd5003686edce6a04"></a>fplGamepadButtonType_ActionY | Action-Y. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05a25bc513f29a63b9041ca10769059dcd7"></a>fplGamepadButtonType_Start | Start. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05a9aac3a7cc349e2b4c65ad449fc20e1b3"></a>fplGamepadButtonType_Back | Back. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05a06b7dd04d1c1aa4010ad19fdfc8abbf8"></a>fplGamepadButtonType_LeftThumb | Left-Thumb. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05a959caff82ede3d602cd1cad12efc1048"></a>fplGamepadButtonType_RightThumb | Right-Thumb. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05a05174deab2e7d0d460f8e747ed08c51f"></a>fplGamepadButtonType_LeftShoulder | Left-Shoulder. |
| <a name="gga9c22becb588a1afe57d40a81b84fba05a54f1e238f9e2cfe2028da32792a53aee"></a>fplGamepadButtonType_RightShoulder | Right-Shoulder. |

Definition at line [10334](final-platform-layer-h#l10334) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaa1c0b7da58c2ee4f065872d13b739013"></a>
## fplGamepadEventType

```c
enum fplGamepadEventType
```

An enumeration of gamepad event types (Connected, Disconnected, StateChanged, etc.).

| Name | Description |
|---|---|
| <a name="ggaa1c0b7da58c2ee4f065872d13b739013abc1312471dd114440909d22a41e115da"></a>fplGamepadEventType_None | No gamepad event. |
| <a name="ggaa1c0b7da58c2ee4f065872d13b739013a62e788ea24cc535326672f9f8b71faef"></a>fplGamepadEventType_Connected | Gamepad connected. |
| <a name="ggaa1c0b7da58c2ee4f065872d13b739013a1be0fdcc6707636d2bbce588fa3ca0a8"></a>fplGamepadEventType_Disconnected | Gamepad disconnected. |
| <a name="ggaa1c0b7da58c2ee4f065872d13b739013a1825e847a6668f5aa4bbad005d56710c"></a>fplGamepadEventType_StateChanged | Gamepad state updated. |

Definition at line [10456](final-platform-layer-h#l10456) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga2696ac91c539fbe3eb1ae1d76a051e1c"></a>
## fplGamepadInputType

```c
enum fplGamepadInputType
```

Source kind referenced by a single [fplGamepadInputBinding](fplGamepadInputBinding-Struct-Reference).

| Name | Description |
|---|---|
| <a name="gga2696ac91c539fbe3eb1ae1d76a051e1caf6ad486021fb65bc60ece9b9f463b50e"></a>fplGamepadInputType_None | Slot is unbound. |
| <a name="gga2696ac91c539fbe3eb1ae1d76a051e1caed0eee3d7ad9120f2491747066f56164"></a>fplGamepadInputType_Button | Digital button at [fplGamepadInputBinding::index](fplGamepadInputBinding-Struct-Reference#a8d3a13586fbc2227f2edebb312341dd5). |
| <a name="gga2696ac91c539fbe3eb1ae1d76a051e1caa49c75e3cc959b2bb6e196cc92ebd584"></a>fplGamepadInputType_Axis | Analog axis at [fplGamepadInputBinding::index](fplGamepadInputBinding-Struct-Reference#a8d3a13586fbc2227f2edebb312341dd5). |
| <a name="gga2696ac91c539fbe3eb1ae1d76a051e1ca6ad15cd25bba6a73b00b46031a4bdbc3"></a>fplGamepadInputType_Hat | Hat (POV) at [fplGamepadInputBinding::index](fplGamepadInputBinding-Struct-Reference#a8d3a13586fbc2227f2edebb312341dd5), sampled with [fplGamepadInputBinding::hatMask](fplGamepadInputBinding-Struct-Reference#a8aefef89e38f8b0d4b43363ca63373f1). |

Definition at line [10510](final-platform-layer-h#l10510) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gab78149cd0b0b0f83ad09e957b1d71bab"></a>
## fplGamepadPlatform

```c
enum fplGamepadPlatform
```

Target platform tag of a [fplGamepadMapping](fplGamepadMapping-Struct-Reference) (mirrors the SDL platform: field).

| Name | Description |
|---|---|
| <a name="ggab78149cd0b0b0f83ad09e957b1d71babad1a8c605054474ad11b87d25ee6de040"></a>fplGamepadPlatform_Unknown | Platform was not specified or is not recognized. |
| <a name="ggab78149cd0b0b0f83ad09e957b1d71babadbbe23a4cf1777108e7226c08edef7e0"></a>fplGamepadPlatform_Windows | Microsoft Windows. |
| <a name="ggab78149cd0b0b0f83ad09e957b1d71babae4291774b6aa4bc01ca1b625ef4bfa2e"></a>fplGamepadPlatform_Linux | Linux (joystick or evdev). |
| <a name="ggab78149cd0b0b0f83ad09e957b1d71baba716601fb07cb091a1b145ced512d8b18"></a>fplGamepadPlatform_MacOS | Apple macOS. |
| <a name="ggab78149cd0b0b0f83ad09e957b1d71baba0c78a29fecb25d02fbb439340376c938"></a>fplGamepadPlatform_Android | Android. |
| <a name="ggab78149cd0b0b0f83ad09e957b1d71babafd20716fd8b3a404571cb795a597fe37"></a>fplGamepadPlatform_iOS | Apple iOS. |

Definition at line [10576](final-platform-layer-h#l10576) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga83004aa202e01b7466034fbe15b9fe81"></a>
## fplInputConnectionState

```c
enum fplInputConnectionState
```

InputDeviceFeatureFlags operator overloads for C++.

Connection state of an input device.

| Name | Description |
|---|---|
| <a name="gga83004aa202e01b7466034fbe15b9fe81a70466d21f58cfc1f77650f6f0b23bd92"></a>fplInputConnectionState_Unknown | Connection state has not been determined. |
| <a name="gga83004aa202e01b7466034fbe15b9fe81a1b4650e68df5ced1a02eac90c1c29350"></a>fplInputConnectionState_Disconnected | Device is not currently connected. |
| <a name="gga83004aa202e01b7466034fbe15b9fe81ab6c8a8aac973ddb60a43b6bdd9b45b33"></a>fplInputConnectionState_Connected | Device is currently connected. |

Definition at line [10716](final-platform-layer-h#l10716) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga59ef02235b792a9dcff14b3a0369525c"></a>
## fplInputDeviceFeatureFlags

```c
enum fplInputDeviceFeatureFlags
```

Bitmask describing the features a single [fplInputDevice](fplInputDevice-Struct-Reference) supports.

| Name | Description |
|---|---|
| <a name="gga59ef02235b792a9dcff14b3a0369525ca792eb059b6ae616df5c691c19fef8c73"></a>fplInputDeviceFeatureFlags_None | No features. |
| <a name="gga59ef02235b792a9dcff14b3a0369525ca7690fe413dcc3c33d4fdbdbadba56e3d"></a>fplInputDeviceFeatureFlags_Polling | Device can be polled for state. |
| <a name="gga59ef02235b792a9dcff14b3a0369525ca5ba2e5b0eeb14102cccbd5ef8947d146"></a>fplInputDeviceFeatureFlags_Events | Device can produce events. |
| <a name="gga59ef02235b792a9dcff14b3a0369525ca934d4a86518706e53c412f273c2c2e28"></a>fplInputDeviceFeatureFlags_Hotplug | Device participates in hotplug notifications. |

Definition at line [10699](final-platform-layer-h#l10699) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ga9185f280678f06dd64a5d6d675a35a73"></a>
## fplKey

```c
enum fplKey
```

An enumeration of mapped keys (Based on MS Virtual-Key-Codes, mostly directly mapped from ASCII).

| Name | Description |
|---|---|
| <a name="gga9185f280678f06dd64a5d6d675a35a73a975f4ffd2cf3b8790511f90a801454f9"></a>fplKey_None | 0x00: None |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a770219054c4a3a8be096872aa8f912c9"></a>fplKey_Backspace | Backspace key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a55ce5b626c300f64c6517677f58db1ea"></a>fplKey_Tab | Tab key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a96ecfd0cba3219851582cd8f32df989c"></a>fplKey_Clear | Clear key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a70bfba55e36a009fe1f338fc8d37668c"></a>fplKey_Return | Return key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a25d2b39c6fca4f0c3f9d528a5d822aa9"></a>fplKey_Shift | Shift key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73acba554e7626ad8461cecfdcf23793c9b"></a>fplKey_Control | Control key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a68fdb5a51ffcaf15d95ec04bfc05dd09"></a>fplKey_Alt | Alt key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a8833c9c9f8112cc215d6962379f86a14"></a>fplKey_Pause | Pause key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ade8df5395d39fc80f66a01e8f726a94a"></a>fplKey_CapsLock | Caps Lock key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73abc3489aa66c065d3de201e4fc22ce16e"></a>fplKey_Escape | Escape key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a6fbeae6138daef2d994fac097433b072"></a>fplKey_Space | Space key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73af422d2e2da753437cea33b126eebad97"></a>fplKey_PageUp | Page Up key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a5e4a6fe895594ac1b70e8391ffa3967e"></a>fplKey_PageDown | Page Down key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a28822e572697f4e80f38b3a1f0ee7f3e"></a>fplKey_End | End key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a52c551399e16569f672b020947abe776"></a>fplKey_Home | Home key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a16edfe1194c2f853bf94960af7084eb1"></a>fplKey_Left | Left arrow key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aa0e049d9346e06c609e9e345c1395831"></a>fplKey_Up | Up arrow key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a7f90af6be3eff1217f91250a301fe2b1"></a>fplKey_Right | Right arrow key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ad7843531de0c77e73fa851ffeb632b57"></a>fplKey_Down | Down arrow key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a4461023ab290933124086f1fa6a64408"></a>fplKey_Select | Select key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ab9095b8d2b4740686a14a2186bd4b2c7"></a>fplKey_Print | Print key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73acfcd36a7e2a0874bbdead3864e5fc0d6"></a>fplKey_Execute | Execute key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aca99e36dbdf4ca98c40a09ea448282dc"></a>fplKey_Snapshot | Snapshot key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a6bff97af6af5125dede4593748dbf411"></a>fplKey_Insert | Insert key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73acb4d98754d1e2bc30628c6f11500b8ff"></a>fplKey_Delete | Delete key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73adc822f2d156a8a1196052cfa91885c6e"></a>fplKey_Help | Help key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a0e5d15923b9d1b99f97b44830f83423c"></a>fplKey_0 | Number 0 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a5505fba90a02b2b0c948186ae8711af9"></a>fplKey_1 | Number 1 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a5df1cab52bbd704bf0fa7bbb20a674c6"></a>fplKey_2 | Number 2 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73acabe2ded263df94b25be3c85a48a3e01"></a>fplKey_3 | Number 3 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73adcbd3d0be21c4fa2843288fbd710b217"></a>fplKey_4 | Number 4 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aad0247f6595cb542036173068f605681"></a>fplKey_5 | Number 5 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a735a5a001674996dfe44aa0633d9b602"></a>fplKey_6 | Number 6 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73abe20fc111280e27e96aeafc5b72da544"></a>fplKey_7 | Number 7 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aac729482093cb7064281e5dc621c0c4d"></a>fplKey_8 | Number 8 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a165956d528804063a286ee72b561ba09"></a>fplKey_9 | Number 9 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a807b803a96e4dd1d281762e8f6920fca"></a>fplKey_A | Letter A key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a11fb617fd1dc82a4ea18d712b51777fd"></a>fplKey_B | Letter B key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73abefa7bee1cb4d912b81260673bd68396"></a>fplKey_C | Letter C key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aa6db1b33555b6eec478f269cfd096e8a"></a>fplKey_D | Letter D key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a1ec90be5b8cb18896cbf44fb7bee0a3f"></a>fplKey_E | Letter E key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a8d7f1744b0ed9595aedfead38e5e2327"></a>fplKey_F | Letter F key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aafd293a57c726af79c065809d0fae351"></a>fplKey_G | Letter G key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ab4d553b5e0906173daeebaee7f2f2cc5"></a>fplKey_H | Letter H key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a429cb28bd47fb68c20d74eeb6fd3c96b"></a>fplKey_I | Letter I key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a3d97dcffe3bd28a4f78b4e319701afce"></a>fplKey_J | Letter J key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aa9911c15f079d3736c4ab53b39e8b857"></a>fplKey_K | Letter K key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a03120786d5d04a3be471184dc37d6b27"></a>fplKey_L | Letter L key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a8f69683e5492800f89d9c7b1d4706a8c"></a>fplKey_M | Letter M key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ae411abffc58238c8f2f61340cfc4da17"></a>fplKey_N | Letter N key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73adada549eebe214f48cbd5f4cd2d051ff"></a>fplKey_O | Letter O key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73af2bc472bc4a9ae9a109d7945920349c9"></a>fplKey_P | Letter P key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a1d4e2908a1f61d06b4e8d933f728d188"></a>fplKey_Q | Letter Q key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a6c3dd5597d425cb20ab06b622656769e"></a>fplKey_R | Letter R key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a2777a8461443ca8ea71dfc9e5013c1d7"></a>fplKey_S | Letter S key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a499d63b900169a211d8ad34c823e2552"></a>fplKey_T | Letter T key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a9a176ed096b26541ffde42189f23137d"></a>fplKey_U | Letter U key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73af3d37d48491f3f39bd73a8c7883a25e7"></a>fplKey_V | Letter V key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ade7051f04b4a90f11c80cc7f9198087d"></a>fplKey_W | Letter W key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a104702a4b0445c7679c24ae0d96fae57"></a>fplKey_X | Letter X key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aaecb7c4680aa440a0c3ba68b7ebcfbf7"></a>fplKey_Y | Letter Y key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aba10015550427f0521a65a935e1b32d9"></a>fplKey_Z | Letter Z key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a1f6d66c9670c72d11e2c067773f98074"></a>fplKey_LeftSuper | Left Super key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a37d04ecbb3228e2d81eea3f93acc04e4"></a>fplKey_RightSuper | Right Super key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a07a01078a97276a01404c99f8e53a3d4"></a>fplKey_Apps | Apps key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a8b4387b1fa9f954e5111130ff8b34414"></a>fplKey_Sleep | Sleep key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a0fc301dc98dd44212645fe6c04466994"></a>fplKey_NumPad0 | NumPad 0 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73acd1db19074b4b0581f01d2eadcb2ea33"></a>fplKey_NumPad1 | NumPad 1 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a554205fdb098c8c1b455033a29a47a25"></a>fplKey_NumPad2 | NumPad 2 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a951a91b4cb2899eb5a2aac0ef2f49c6c"></a>fplKey_NumPad3 | NumPad 3 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a00d58c9eee3198942b6bfb8653995fa9"></a>fplKey_NumPad4 | NumPad 4 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a8c7eb9b9640017d2d0367edbf7d2c369"></a>fplKey_NumPad5 | NumPad 5 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a19266d80cee2e6805518a89e289e5c36"></a>fplKey_NumPad6 | NumPad 6 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a4a9da21de93012fe9aa8e360c6b254fb"></a>fplKey_NumPad7 | NumPad 7 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a9495f107f2f025af55fed9b213c8caf4"></a>fplKey_NumPad8 | NumPad 8 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ad181b73d320f6c9abbfaa7aa2a9f28dd"></a>fplKey_NumPad9 | NumPad 9 key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a2ea8a5c1498f4683bf66073b1d543ff0"></a>fplKey_Multiply | Multiply key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a2a8070720f461e9d63a7ede7a666bb56"></a>fplKey_Add | Add key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ad5d7aa6296ca78facc90d6a0a8a7a9e9"></a>fplKey_Separator | Separator key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a4349bc66ee9685172fe025240f6b8f65"></a>fplKey_Substract | Subtract key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a21de3a5cb01d8f1c7da1ba4b11bca2b7"></a>fplKey_Decimal | Decimal key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a5a77f6d5652e92cd5f3d48799e583e6c"></a>fplKey_Divide | Divide key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a1bd1c5f8131c3c90cf3ceab5ef8f030e"></a>fplKey_F1 | Function key F1. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aa4e8719d8c00089b06d15ee80061a5be"></a>fplKey_F2 | Function key F2. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aedfa5fb77f8e0d3380ba10c87f2f77b5"></a>fplKey_F3 | Function key F3. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ae031642593222c20cca3e964ce0c41fe"></a>fplKey_F4 | Function key F4. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aca8d10e48c0d1cb095c8d55e292dcab7"></a>fplKey_F5 | Function key F5. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a49fa424d4cb19b9cea98a51ac2c69e78"></a>fplKey_F6 | Function key F6. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a530db352018ec2fe21c1084908d4ee1a"></a>fplKey_F7 | Function key F7. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a5ad752e8d966cec6ce05b05935bd1c5a"></a>fplKey_F8 | Function key F8. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a7360ac9759bd47c36c9ed0fef000cb45"></a>fplKey_F9 | Function key F9. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a67f6b6788e63fbf10c0f6b60eeb0fa24"></a>fplKey_F10 | Function key F10. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a9add3d07280e24836c37da456d9c9257"></a>fplKey_F11 | Function key F11. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a37d1b526ada7484686a2e7df88056c91"></a>fplKey_F12 | Function key F12. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aae98fecb3a8f865471be479cb6f77054"></a>fplKey_F13 | Function key F13. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a39a49129a5814102bc8e2fb26b4e0426"></a>fplKey_F14 | Function key F14. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ac0ff8949ff0c0741191c501149560a38"></a>fplKey_F15 | Function key F15. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a8fb5714773a9623d87eb45b6b749607a"></a>fplKey_F16 | Function key F16. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aca9ca8fdcf96a5e286655a44ba0969ca"></a>fplKey_F17 | Function key F17. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a241316963f6f7e4631ab2d4195aecb19"></a>fplKey_F18 | Function key F18. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a472a54bfe67ed730f3d2819a75fea90c"></a>fplKey_F19 | Function key F19. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a8db4b753e020bc6974a089cbc87d7e23"></a>fplKey_F20 | Function key F20. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a8d5cbe64273442df14271c8a7c3c2814"></a>fplKey_F21 | Function key F21. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ac1be9daba5bad3566539ade343fd0c3d"></a>fplKey_F22 | Function key F22. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a2bf3c860fe60914e6a2ea88cc537174d"></a>fplKey_F23 | Function key F23. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aad3ea3a872591d2fff552ec19afa6a59"></a>fplKey_F24 | Function key F24. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a29f16208a8f77704952267d1177235ed"></a>fplKey_NumLock | Num Lock key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73acf7ec1515b55884fa92cf809719adc8e"></a>fplKey_Scroll | Scroll Lock key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73acf6aa2f25f025462010802aa889e5c74"></a>fplKey_LeftShift | Left Shift key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73af3862ebeb33f92943c72d394d2daa799"></a>fplKey_RightShift | Right Shift key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a807ff3a11778835b22a5e167c0507a25"></a>fplKey_LeftControl | Left Control key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a9dbfc897b0e9020b7dfb745abdae44ab"></a>fplKey_RightControl | Right Control key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a222993cdec74aeb7e713af9b6aa1ab00"></a>fplKey_LeftAlt | Left Alt key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a0770c1b42f8487adf91d57ae93fe92c2"></a>fplKey_RightAlt | Right Alt key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73afa9c9c56f611c27d761d61c2a8a6a094"></a>fplKey_VolumeMute | Volume Mute key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ab10012ec2cd13a63f867cf8de746b4a1"></a>fplKey_VolumeDown | Volume Down key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a605fc1155bb03d0e3df19aa56763091c"></a>fplKey_VolumeUp | Volume Up key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a806edd78d27c228603408be5260f040c"></a>fplKey_MediaNextTrack | Media Next Track key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a3fa305c7b4d06e6358045e24315279fa"></a>fplKey_MediaPrevTrack | Media Previous Track key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a3856639d3ba23c243c55b8ba6a27478e"></a>fplKey_MediaStop | Media Stop key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a2b11b910712cbcd1f03cdbc8b3c0b50c"></a>fplKey_MediaPlayPause | Media Play/Pause key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a86ee1b3c7c818935a6c6915dfb4a4d8a"></a>fplKey_Oem1 | '/?' for US. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a5ba5b4e42891645ccf3664960323d457"></a>fplKey_OemPlus | '+' for any country. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73aeffb978cdb08ce668309720b4fcbee32"></a>fplKey_OemComma | ',' for any country. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a7c95c13bf08c3a6cadbed2ae468837cd"></a>fplKey_OemMinus | '-' for any country. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a8a6a14063db51781a9e43a722cebac16"></a>fplKey_OemPeriod | '.' for any country. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73af74d497fde6882f40a60f4e4c653a0eb"></a>fplKey_Oem2 | '/?' for US. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a01632612743d6ecb37c1f98f9b21cc21"></a>fplKey_Oem3 | '\`~' for US. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a11c0fbb1d3fc8a3b3845e83719deeb0d"></a>fplKey_Oem4 | '\[{' for US. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a1e8356bc0d3582762061bdc745670cb0"></a>fplKey_Oem5 | '\|' for US. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73adc57011a6640874f2418936d41143068"></a>fplKey_Oem6 | '\]}' for US. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a39ae517d665b3f5223eb5089f5fef138"></a>fplKey_Oem7 | ''"' for US. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73a73403f6c0d477561ac981d518d2b7426"></a>fplKey_Oem8 | OEM specific key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ac18cdd873a1c8e688b3f8f1dc5969230"></a>fplKey_Last | Last key. |
| <a name="gga9185f280678f06dd64a5d6d675a35a73ac05e587bea4acfa2be1c8d166143e34e"></a>fplKey_First | First key. |

Definition at line [9864](final-platform-layer-h#l09864) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gad7f0f4414347fab47a40664c04ad6b1f"></a>
## fplKeyboardModifierFlags

```c
enum fplKeyboardModifierFlags
```

An enumeration of keyboard modifier flags.

| Name | Description |
|---|---|
| <a name="ggad7f0f4414347fab47a40664c04ad6b1fa5ba89ec4529bff6e260270988570646b"></a>fplKeyboardModifierFlags_None | No modifiers. |
| <a name="ggad7f0f4414347fab47a40664c04ad6b1fa27e23992edf2cc653efaeafff63e5dd4"></a>fplKeyboardModifierFlags_LAlt | Left alt key is down. |
| <a name="ggad7f0f4414347fab47a40664c04ad6b1fa1651e7b9cba510a91e234eee806e31dc"></a>fplKeyboardModifierFlags_RAlt | Right alt key is down. |
| <a name="ggad7f0f4414347fab47a40664c04ad6b1fae41e1e2776debce9590fc2471b8dd97a"></a>fplKeyboardModifierFlags_LCtrl | Left ctrl key is down. |
| <a name="ggad7f0f4414347fab47a40664c04ad6b1fa87d6ddda67a213ab78eed0fef9af5972"></a>fplKeyboardModifierFlags_RCtrl | Right ctrl key is down. |
| <a name="ggad7f0f4414347fab47a40664c04ad6b1fa8e7995d5c91c5b79d4ee90a1e3bb73e5"></a>fplKeyboardModifierFlags_LShift | Left shift key is down. |
| <a name="ggad7f0f4414347fab47a40664c04ad6b1fa9a08767ddad969ae36aa21668a8b4ffd"></a>fplKeyboardModifierFlags_RShift | Right shift key is down. |
| <a name="ggad7f0f4414347fab47a40664c04ad6b1fab86ad0f3b75d36c18fbff54afacd607e"></a>fplKeyboardModifierFlags_LSuper | Left super key is down. |
| <a name="ggad7f0f4414347fab47a40664c04ad6b1fac2a384f1ef0d4a9ceef788e37dfd866c"></a>fplKeyboardModifierFlags_RSuper | Right super key is down. |
| <a name="ggad7f0f4414347fab47a40664c04ad6b1fada5cc5d2922f708ff6b19eab78d12eb4"></a>fplKeyboardModifierFlags_CapsLock | Capslock state is active. |
| <a name="ggad7f0f4414347fab47a40664c04ad6b1fa71ad59175bbb51afe960e3f2152298d5"></a>fplKeyboardModifierFlags_NumLock | Numlock state is active. |
| <a name="ggad7f0f4414347fab47a40664c04ad6b1fa8eefeb97ac1f44a4d196c7fa542907a8"></a>fplKeyboardModifierFlags_ScrollLock | Scrolllock state is active. |

Definition at line [10201](final-platform-layer-h#l10201) of file [final_platform_layer.h](final-platform-layer-h).

<a name="gaa049d283866709b2444033d301d52adb"></a>
## fplMouseButtonType

```c
enum fplMouseButtonType
```

An enumeration of mouse button types (Left, Right, etc.).

| Name | Description |
|---|---|
| <a name="ggaa049d283866709b2444033d301d52adbaf6a85f4d5885cff0e63cccfb8f09e7ea"></a>fplMouseButtonType_None | No mouse button. |
| <a name="ggaa049d283866709b2444033d301d52adbaaf45872623cad6572bb50d4b4acce2fa"></a>fplMouseButtonType_Left | Left mouse button. |
| <a name="ggaa049d283866709b2444033d301d52adba86c69eefd23369a743dc17634eb019fa"></a>fplMouseButtonType_Right | Right mouse button. |
| <a name="ggaa049d283866709b2444033d301d52adba235bd86d04f89a868d10e654a71af035"></a>fplMouseButtonType_Middle | Middle mouse button. |
| <a name="ggaa049d283866709b2444033d301d52adbacc3631aa8b4d6b059a7aa6ecd8f99233"></a>fplMouseButtonType_X1 | First extended mouse button (typically "back"). |
| <a name="ggaa049d283866709b2444033d301d52adba61bf1c1e2ec79166a265311b718a5a66"></a>fplMouseButtonType_X2 | Second extended mouse button (typically "forward"). |
| <a name="ggaa049d283866709b2444033d301d52adba7aadd65c36b6626ff7b3fa801d93b058"></a>fplMouseButtonType_MaxCount | Max mouse button count. |

Definition at line [10261](final-platform-layer-h#l10261) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-func-members"></a>
## Function Documentation

<a name="ga5ddf5a0af23414f3234210b78a3348e8"></a>
## fplFindInputDevice()

```c
fpl_common_api bool fplFindInputDevice ( const fplInputDeviceGuid * guid, fplInputDevice * outDevice )
```

Looks up a single device by its GUID.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | guid | Reference to the GUID to find. |
| \[out\] | outDevice | Reference to the destination structure. |

> **Returns:** True when the device was found, false otherwise.

<a name="gab5f976191089264ff22a80404bb6e7b5"></a>
## fplGamepadMappingApply()

```c
fpl_common_api bool fplGamepadMappingApply ( const fplGamepadMapping * mapping, const fplGamepadData * input, fplGamepadState * outState )
```

Applies a [fplGamepadMapping](fplGamepadMapping-Struct-Reference) over a raw device snapshot and writes the result into `outState`.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | mapping | Mapping to evaluate. |
| \[in\] | input | Raw device snapshot collected by the backend. |
| \[out\] | outState | Logical gamepad state populated from the mapping. |

> **Returns:** false when any pointer is null, true on success. Buttons and analog axes are written; deviceName/isConnected/isActive are left untouched.

<a name="ga3fac7cd42d1c3fdd44be682057471200"></a>
## fplGamepadMappingApplyDefault()

```c
fpl_common_api bool fplGamepadMappingApplyDefault ( const fplGamepadData * input, fplGamepadState * outState )
```

Applies the built-in default convention to a raw device snapshot when no mapping is installed.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | input | Raw device snapshot collected by the backend. |
| \[out\] | outState | Logical gamepad state populated from the default convention. |

> **Returns:** false when any pointer is null, true on success.

> **Note:** The default convention follows SDL's "unknown DInput device" layout — buttons 0..3 → A/B/X/Y, 4/5 → shoulders, 8/9 → back/start, 10/11 → thumb buttons; axes 0/1 → left stick, 2/5 → right stick (XYZ-RZ DInput quirk), 6/7 → triggers; hat\[0\] → dpad. Backends that produce a different raw layout (e.g. Linux joydev) should still align with this ordering for the default to be useful.

<a name="ga6790cc9d780709ee1067b42549aa0bcc"></a>
## fplGetGamepadDevices()

```c
fpl_common_api uint32_t fplGetGamepadDevices ( fplInputDevice * outDevices, const uint32_t maxDevices )
```

Convenience wrapper that returns devices with [fplInputSourceType_Gamepad](Settings-Configurations#gga21669fd84cb010b7a08385106ca6d2d0a634c5851d67be95635e98193f1688e93).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outDevices | Caller-supplied array, may be null when `maxDevices` is 0. |
| \[in\] | maxDevices | Capacity of `outDevices`. |

> **Returns:** Returns the number of devices written, or the number of available devices when
> 
> `outDevices`
> is null or
> 
> `maxDevices`
> is 0.

> **See also:** [fplGetInputDevices()](#gad19cbacdb9b0718caabdeac505703cee)

<a name="gaa977aee50d8dc6d587446d4a1e1ac0aa"></a>
## fplGetInputBackendSupport()

```c
fpl_common_api uint32_t fplGetInputBackendSupport ( fplInputBackendSupport * outSupports, const uint32_t maxCount )
```

Writes capabilities of all known input backends into `outSupports`.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outSupports | Caller-supplied array, may be null when `maxCount` is 0. |
| \[in\] | maxCount | Capacity of `outSupports`. |

> **Returns:** Number of backend descriptors written, or the total count when
> 
> `outSupports`
> is null.

<a name="gad4fe1de078fb8ce3f9ebf5c135cbafba"></a>
## fplGetInputBackendSupportByType()

```c
fpl_common_api bool fplGetInputBackendSupportByType ( const fplInputBackendType type, fplInputBackendSupport * outSupport )
```

Looks up the support descriptor for a single backend type.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | type | The backend type to query. |
| \[out\] | outSupport | Reference to the destination structure. |

> **Returns:** True when the backend is known to the build, false otherwise.

<a name="gad19cbacdb9b0718caabdeac505703cee"></a>
## fplGetInputDevices()

```c
fpl_common_api uint32_t fplGetInputDevices ( const fplInputSourceType sourceFilter, fplInputDevice * outDevices, const uint32_t maxDevices )
```

Enumerates all input devices currently known to the input subsystem.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | sourceFilter | Bitmask of [fplInputSourceType](Settings-Configurations#ga21669fd84cb010b7a08385106ca6d2d0) to filter by, or [fplInputSourceType_All](Settings-Configurations#gga21669fd84cb010b7a08385106ca6d2d0a9bde35ac6d49787030bcac0ef584766e). |
| \[out\] | outDevices | Caller-supplied array, may be null when `maxDevices` is 0. |
| \[in\] | maxDevices | Capacity of `outDevices`. |

> **Returns:** Returns the number of devices written, or the number of available devices when
> 
> `outDevices`
> is null or
> 
> `maxDevices`
> is 0.

<a name="gaf70109b7cad0f2ce59f33edb78c0ef41"></a>
## fplGetKeyboardDevices()

```c
fpl_common_api uint32_t fplGetKeyboardDevices ( fplInputDevice * outDevices, const uint32_t maxDevices )
```

Convenience wrapper that returns devices with [fplInputSourceType_Keyboard](Settings-Configurations#gga21669fd84cb010b7a08385106ca6d2d0a5183927096ec1552ed3e2822fccd1db2).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outDevices | Caller-supplied array, may be null when `maxDevices` is 0. |
| \[in\] | maxDevices | Capacity of `outDevices`. |

> **Returns:** Returns the number of devices written, or the number of available devices when
> 
> `outDevices`
> is null or
> 
> `maxDevices`
> is 0.

> **See also:** [fplGetInputDevices()](#gad19cbacdb9b0718caabdeac505703cee)

<a name="gaccfba437722b033ff1bfdaae3ecf6ace"></a>
## fplGetMouseDevices()

```c
fpl_common_api uint32_t fplGetMouseDevices ( fplInputDevice * outDevices, const uint32_t maxDevices )
```

Convenience wrapper that returns devices with [fplInputSourceType_Mouse](Settings-Configurations#gga21669fd84cb010b7a08385106ca6d2d0a5e866a7e90511bb9cef59b023b9cd96e).

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outDevices | Caller-supplied array, may be null when `maxDevices` is 0. |
| \[in\] | maxDevices | Capacity of `outDevices`. |

> **Returns:** Returns the number of devices written, or the number of available devices when
> 
> `outDevices`
> is null or
> 
> `maxDevices`
> is 0.

> **See also:** [fplGetInputDevices()](#gad19cbacdb9b0718caabdeac505703cee)

<a name="ga10c2a18507af9329ca9c8fa00a097e00"></a>
## fplKeyGetName()

```c
fpl_common_api const char * fplKeyGetName ( const fplKey key)
```

Gets the string representation of the given key.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[in\] | key | The enumeration value [fplKey](#ga9185f280678f06dd64a5d6d675a35a73). |

> **Returns:** Returns a string for the given key.

<a name="ga1bc15798e3128e01cdcf09d0f1f0d567"></a>
## fplPollGamepadStates()

```c
fpl_platform_api bool fplPollGamepadStates ( fplGamepadStates * outStates)
```

Polls the current gamepad states and writes it out into the output structure.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outStates | Reference to the gamepad states structure [fplGamepadStates](fplGamepadStates-Struct-Reference). |

> **Returns:** Returns true when a gamepad backend has reported a gamepad, false when none was reported, gamepads are not enabled, the platform is not initialized or
> 
> `outStates`
> is fpl_null. Use
> 
> [fplGamepadState::isConnected](fplGamepadState-Struct-Reference#a3e908d1921955f29be07da1e293dc5ca)
> to see which slots hold a connected gamepad.

> **Note:** On Unix/BSD there is no gamepad backend, this always returns false.

> **See also:** [Gamepad](Polling-of-input-states#subsection_category_input_polling_gamepad)

<a name="ga851f0ff6e1d610720448215ab8214415"></a>
## fplPollKeyboardState()

```c
fpl_platform_api bool fplPollKeyboardState ( fplKeyboardState * outState)
```

Polls the current keyboard state and writes it out into the output structure.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outState | Reference to the keyboard state structure [fplKeyboardState](fplKeyboardState-Struct-Reference). |

> **Returns:** Returns true when a keyboard backend has written the state, false when the keyboard is not enabled, no keyboard backend is active, the platform is not initialized or
> 
> `outState`
> is fpl_null.

> **See also:** [Keyboard](Polling-of-input-states#subsection_category_input_polling_keyboard)

<a name="ga40c1f514d32cd8738da11c44e77f4710"></a>
## fplPollMouseState()

```c
fpl_platform_api bool fplPollMouseState ( fplMouseState * outState)
```

Polls the current mouse state and writes it out into the output structure.

**Parameters**

| Direction | Parameter | Description |
|---|---|---|
| \[out\] | outState | Reference to the mouse state structure [fplMouseState](fplMouseState-Struct-Reference). |

> **Returns:** Returns true when a mouse backend has written the state, false when the mouse is not enabled, no mouse backend is active, the platform is not initialized or
> 
> `outState`
> is fpl_null.

> **See also:** [Mouse](Polling-of-input-states#subsection_category_input_polling_mouse)

<a name="gadd1d5c8312f46b8f17cc514d86755cc3"></a>
## fplUpdateInputDevices()

```c
fpl_common_api bool fplUpdateInputDevices ( void )
```

Refreshes the input subsystem's device list and processes pending hotplug events.

> **Returns:** Returns false when the platform is not initialized or the input events are disabled (
> 
> [fplInputSettings::disabledEvents](fplInputSettings-Struct-Reference#a99ce4a7d960929a39e9c8649a87ff436)
> ), true otherwise.
