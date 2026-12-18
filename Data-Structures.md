Here are the data structures with brief descriptions:

| Name | Description |
|---|---|
| C[fplARMCPUCapabilities](fplARMCPUCapabilities-Struct-Reference) | Container storing the capabilities of an ARM CPU |
| C[fplAudioChannelMap](fplAudioChannelMap-Struct-Reference) | Stores the mapping of all audio channels to an audio speaker |
| C[fplAudioDeviceID](fplAudioDeviceID-Union-Reference) | Stores the ID of the underlying backend |
| C[fplAudioDeviceInfo](fplAudioDeviceInfo-Struct-Reference) | Stores the name and the ID of the audio device |
| C[fplAudioFormat](fplAudioFormat-Struct-Reference) | Stores audio format properties, such as type, sample rate, channels, etc |
| C[fplAudioSettings](fplAudioSettings-Struct-Reference) | Stores audio settings, such as format, device info, callbacks, backend, etc |
| C[fplColor32](fplColor32-Union-Reference) | Defines a 32-bit color in format BGRA |
| C[\[struct\].components](fplColor32-struct-components-Struct-Reference) |  |
| C[fplConditionVariable](fplConditionVariable-Struct-Reference) | Stores the condition variable structure |
| C[fplConsoleSettings](fplConsoleSettings-Struct-Reference) | Stores the title and options for the console |
| C[fplCPUCapabilities](fplCPUCapabilities-Struct-Reference) | Container storing the capabilities of a CPU |
| C[\[union\].__unnamed0__](fplCPUCapabilities-union-unnamed0-Union-Reference) |  |
| C[fplCPUIDLeaf](fplCPUIDLeaf-Union-Reference) | Container representing the 4-registers for a CPU-Leaf (EAX, EBX, ECX, EDX) |
| C[\[struct\].__unnamed0__](fplCPUIDLeaf-struct-unnamed0-Struct-Reference) |  |
| C[fplDateTime](fplDateTime-Struct-Reference) | Stores a date and time with milliseconds, including the UTC offset |
| C[fplDateTimeCreationResult](fplDateTimeCreationResult-Struct-Reference) | Stores the result of a date time creation |
| C[fplDateTimeResult](fplDateTimeResult-Struct-Reference) | Stores the components for a date and time, that may be computed from a date time stamp |
| C[fplDisplayInfo](fplDisplayInfo-Struct-Reference) | A struct containing information about a display |
| C[fplDisplayMode](fplDisplayMode-Struct-Reference) | A structure containing one set of display mode settings, such as size, refresh rate, etc |
| C[fplDynamicLibraryHandle](fplDynamicLibraryHandle-Struct-Reference) | Stores the internal handle to a dynamic library |
| C[fplEndianess](fplEndianess-Union-Reference) | Byte-order probe union that overlays a 32-bit integer with its raw bytes |
| C[fplEvent](fplEvent-Struct-Reference) | A structure containing event data for all event types (Window, Keyboard, Mouse, etc.) |
| C[\[union\].__unnamed0__](fplEvent-union-unnamed0-Union-Reference) |  |
| C[fplFileEntry](fplFileEntry-Struct-Reference) | A structure containing the information for a file or directory (name, type, attributes, etc.) |
| C[fplFileHandle](fplFileHandle-Struct-Reference) | The file handle structure |
| C[fplFilePermissions](fplFilePermissions-Union-Reference) | FplFilePermissionMasks operator overloads for C++ |
| C[\[struct\].__unnamed0__](fplFilePermissions-struct-unnamed0-Struct-Reference) |  |
| C[fplFileTimeStamps](fplFileTimeStamps-Struct-Reference) | A structure containing timestamps for creation/access/modify date |
| C[fplGamepadButton](fplGamepadButton-Struct-Reference) | A structure containing properties for a gamepad button (IsDown, etc.) |
| C[fplGamepadData](fplGamepadData-Struct-Reference) | Backend-agnostic snapshot of raw device input that a [fplGamepadMapping](fplGamepadMapping-Struct-Reference) operates on |
| C[fplGamepadEvent](fplGamepadEvent-Struct-Reference) | A structure containing gamepad event data (Type, Device, State, etc.) |
| C[fplGamepadInfo](fplGamepadInfo-Struct-Reference) | Read-only description of a controller passed to a [fpl_gamepad_mapping_resolver_callback](Settings-Configurations#ga48f84bbce02ab3aa1e3f9d9a6a8db571) at connect time |
| C[fplGamepadInputBinding](fplGamepadInputBinding-Struct-Reference) | Describes the raw input source bound to one logical FPL gamepad button or axis slot |
| C[fplGamepadMapping](fplGamepadMapping-Struct-Reference) | A complete mapping of raw device inputs onto FPL's logical gamepad layout |
| C[fplGamepadSettings](fplGamepadSettings-Struct-Reference) | Stores the settings for controlling how gamepads are handled |
| C[fplGamepadState](fplGamepadState-Struct-Reference) | A structure containing the entire gamepad state, that defines a full gamepad state in XInput/XBox layout |
| C[\[union\].__unnamed0__](fplGamepadState-union-unnamed0-Union-Reference) |  |
| C[\[struct\].__unnamed0__.__unnamed0__](fplGamepadState-struct-unnamed0-unnamed0-Struct-Reference) |  |
| C[\[union\].__unnamed0__.__unnamed0__.__unnamed0__](fplGamepadState-union-unnamed0-unnamed0-unnamed0-Union-Reference) |  |
| C[\[struct\].__unnamed0__.__unnamed0__.__unnamed0__.__unnamed0__](fplGamepadState-struct-unnamed0-unnamed0-unnamed0-unnamed0-Struct-Reference) |  |
| C[\[struct\].__unnamed0__.__unnamed0__.__unnamed0__.__unnamed1__](fplGamepadState-struct-unnamed0-unnamed0-unnamed0-unnamed1-Struct-Reference) |  |
| C[fplGamepadStates](fplGamepadStates-Struct-Reference) | A struct containing the full state for all gamepad devices |
| C[fplGraphicsApiSettings](fplGraphicsApiSettings-Struct-Reference) | Stores graphics API settings |
| C[fplImageSource](fplImageSource-Struct-Reference) | Stores data for working with an image source |
| C[fplInputBackendMask](fplInputBackendMask-Struct-Reference) | Bitmask of enabled [fplInputBackendType](Settings-Configurations#gac79f2e90e55071ee79ac90fe8e4cf849) values |
| C[fplInputBackendSupport](fplInputBackendSupport-Struct-Reference) | Describes the capabilities of a single input backend |
| C[fplInputDevice](fplInputDevice-Struct-Reference) | Describes a single input device exposed by some backend |
| C[\[union\].state](fplInputDevice-union-state-Union-Reference) |  |
| C[fplInputDeviceGuid](fplInputDeviceGuid-Struct-Reference) | A 128-bit identifier uniquely identifying an input device across backends |
| C[fplInputSettings](fplInputSettings-Struct-Reference) | Stores input settings |
| C[fplInternalConditionVariable](fplInternalConditionVariable-Union-Reference) | Stores the internal condition variable for any platform |
| C[fplInternalDynamicLibraryHandle](fplInternalDynamicLibraryHandle-Union-Reference) | Stores the library handle for any platform |
| C[fplInternalFileEntryHandle](fplInternalFileEntryHandle-Union-Reference) | FileAttributeFlags operator overloads for C++ |
| C[fplInternalFileHandle](fplInternalFileHandle-Union-Reference) | A union containing the internal file handle for any platform |
| C[fplInternalFileRootInfo](fplInternalFileRootInfo-Struct-Reference) | A structure containing the internal root file information |
| C[fplInternalMutexHandle](fplInternalMutexHandle-Union-Reference) | Stores the internal mutex handle for any platform |
| C[fplInternalProcessHandle](fplInternalProcessHandle-Union-Reference) | A union containing the internal process handle for any platform |
| C[fplInternalSemaphoreHandle](fplInternalSemaphoreHandle-Union-Reference) | Stores the internal semaphore handle for any platform |
| C[fplInternalSignalHandle](fplInternalSignalHandle-Union-Reference) | Stores the internal signal handle for any platform |
| C[fplInternalSocketHandle](fplInternalSocketHandle-Union-Reference) | A union containing the internal socket handle for any platform |
| C[fplInternalThreadHandle](fplInternalThreadHandle-Union-Reference) | Stores the thread handle for any platform |
| C[fplKeyboardEvent](fplKeyboardEvent-Struct-Reference) | A structure containing keyboard event data (Type, Keycode, Mapped key, etc.) |
| C[fplKeyboardState](fplKeyboardState-Struct-Reference) | A struct containing the full keyboard state |
| C[fplLocaleSettings](fplLocaleSettings-Struct-Reference) | Stores locale specific settings that may control how any string formatting is handled |
| C[fplLogSettings](fplLogSettings-Struct-Reference) | Stores log settings |
| C[fplLogWriter](fplLogWriter-Struct-Reference) | Stores log writer settings |
| C[fplLogWriterConsole](fplLogWriterConsole-Struct-Reference) | Log writer flags enumeration operators |
| C[fplLogWriterCustom](fplLogWriterCustom-Struct-Reference) | Stores custom logging properties |
| C[fplMemoryAllocationSettings](fplMemoryAllocationSettings-Struct-Reference) | Stores settings for memory allocation usage |
| C[fplMemoryBlock](fplMemoryBlock-Struct-Reference) | Stores properties that represents any block of memory |
| C[fplMemoryInfos](fplMemoryInfos-Struct-Reference) | Stores information about the current memory usage |
| C[fplMemorySettings](fplMemorySettings-Struct-Reference) | Stores memory settings for dynamic and temporary allocations |
| C[fplMouseEvent](fplMouseEvent-Struct-Reference) | A structure containing mouse event data (Type, Button, Position, etc.) |
| C[fplMouseState](fplMouseState-Struct-Reference) | A struct containing the full mouse state |
| C[fplMutexHandle](fplMutexHandle-Struct-Reference) | Stores the mutex handle structure |
| C[fplNetworkAddressIPv4](fplNetworkAddressIPv4-Union-Reference) | An IPv4 address in network byte order |
| C[fplNetworkAddressIPv6](fplNetworkAddressIPv6-Union-Reference) | An IPv6 address in network byte order |
| C[fplNetworkEndpoint](fplNetworkEndpoint-Struct-Reference) | Stores an endpoint: an IPv4/IPv6 address with a port, or the path of a local socket |
| C[\[union\].__unnamed0__](fplNetworkEndpoint-union-unnamed0-Union-Reference) |  |
| C[fplNetworkPingResult](fplNetworkPingResult-Struct-Reference) | Stores the reply of [fplNetworkPing()](Network-ICMP-ping#ga99e20d9b973fa95a31749225f1affe2b) |
| C[fplNetworkPollEntry](fplNetworkPollEntry-Struct-Reference) | FplNetworkPollFlags operator overloads for C++ |
| C[fplNetworkResolveHints](fplNetworkResolveHints-Struct-Reference) | FplNetworkResolveFlags operator overloads for C++ |
| C[fplNetworkSocket](fplNetworkSocket-Struct-Reference) | FplNetworkSocketFlags operator overloads for C++ |
| C[fplOpenGLSettings](fplOpenGLSettings-Struct-Reference) | Stores OpenGL video settings |
| C[fplOpenGLVersion](fplOpenGLVersion-Struct-Reference) | Stores an OpenGL version together with its profile, an entry of [fplOpenGLSettings::fallbackVersions](fplOpenGLSettings-Struct-Reference#a36862e72e7c618c8114c948ba87fe010) |
| C[fplOSVersionInfos](fplOSVersionInfos-Struct-Reference) | Stores the version information for the operating system |
| C[fplProcessBuffer](fplProcessBuffer-Struct-Reference) | Stores a captured text block, allocated by FPL and released by [fplProcessFreeResult()](Process-functions#gae4c9cd46e8d4b2c41875d7ee6a0bd23f) |
| C[fplProcessContext](fplProcessContext-Struct-Reference) | FplProcessFlags operator overloads for C++ |
| C[fplProcessHandle](fplProcessHandle-Struct-Reference) | The process handle structure |
| C[fplProcessResult](fplProcessResult-Struct-Reference) | Stores the result of a process start/wait |
| C[fplSemaphoreHandle](fplSemaphoreHandle-Struct-Reference) | Stores the semaphore handle structure |
| C[fplSettings](fplSettings-Struct-Reference) | Stores settings, such as window, video, etc |
| C[fplSignalHandle](fplSignalHandle-Struct-Reference) | Stores the signal handle structure |
| C[fplSpecificAudioSettings](fplSpecificAudioSettings-Union-Reference) | Stores backend-specific audio settings |
| C[fplThreadHandle](fplThreadHandle-Struct-Reference) | Stores the thread handle structure |
| C[fplThreadParameters](fplThreadParameters-Struct-Reference) | Stores creation parameters for [fplThreadCreateWithParameters()](Threading-and-synchronizations-routines#ga02f4f0c966644f8fc5d503b8ad7e6421) |
| C[fplTimestamp](fplTimestamp-Union-Reference) | Stores a timestamp, used for delta measurements only |
| C[fplVersionInfo](fplVersionInfo-Struct-Reference) | Stores version information |
| C[\[union\].version](fplVersionInfo-union-version-Union-Reference) |  |
| C[\[struct\].version.parts](fplVersionInfo-struct-version-parts-Struct-Reference) |  |
| C[fplVideoBackBuffer](fplVideoBackBuffer-Struct-Reference) | A structure containing video backbuffer properties |
| C[fplVideoRect](fplVideoRect-Struct-Reference) | A structure defining a video rectangle's position and size |
| C[fplVideoRequirements](fplVideoRequirements-Union-Reference) | Stores the video requirements for the desired video backend |
| C[fplVideoRequirementsVulkan](fplVideoRequirementsVulkan-Struct-Reference) | Stores the requirements for the Vulkan video backend |
| C[fplVideoSettings](fplVideoSettings-Struct-Reference) | Stores video settings such as backend, v-sync, API-settings, etc |
| C[fplVideoSurface](fplVideoSurface-Struct-Reference) | Stores the surface properties for the active video backend |
| C[fplVideoSurfaceOpenGL](fplVideoSurfaceOpenGL-Struct-Reference) | Stores the surface properties for the OpenGL video backend |
| C[fplVideoSurfaceVulkan](fplVideoSurfaceVulkan-Struct-Reference) | Stores the surface properties for the Vulkan video backend |
| C[fplVideoWindow](fplVideoWindow-Union-Reference) | Stores the video window handles |
| C[fplVulkanSettings](fplVulkanSettings-Struct-Reference) | Stores Vulkan video settings |
| C[fplWindowCallbacks](fplWindowCallbacks-Struct-Reference) | Stores the window callbacks |
| C[fplWindowDropFiles](fplWindowDropFiles-Struct-Reference) | A structure containing number and dropped files information |
| C[fplWindowEvent](fplWindowEvent-Struct-Reference) | A structure containing window event data (Size, Position, etc.) |
| C[\[union\].__unnamed0__](fplWindowEvent-union-unnamed0-Union-Reference) |  |
| C[fplWindowHandle](fplWindowHandle-Struct-Reference) | The opaque handle of a window, used by the Multi variants of the window functions (e.g |
| C[fplWindowPosition](fplWindowPosition-Struct-Reference) | Stores the position of a window |
| C[fplWindowSettings](fplWindowSettings-Struct-Reference) | Stores window settings, such as size, title, etc |
| C[fplWindowSize](fplWindowSize-Struct-Reference) | Stores the size of a window |
| C[fplX86CPUCapabilities](fplX86CPUCapabilities-Struct-Reference) | Container storing the capabilities of an x86 CPU |
