# Data Structures

Here are the data structures with brief descriptions:

| Name | Description |
|---|---|
| C[fplARMCPUCapabilities](structfpl_a_r_m_c_p_u_capabilities) | Container storing the capabilities of an ARM CPU |
| C[fplAudioChannelMap](structfpl_audio_channel_map) | Stores the mapping of all audio channels to an audio speaker |
| C[fplAudioDeviceID](unionfpl_audio_device_i_d) | Stores the ID of the underlying backend |
| C[fplAudioDeviceInfo](structfpl_audio_device_info) | Stores the name and the ID of the audio device |
| C[fplAudioFormat](structfpl_audio_format) | Stores audio format properties, such as type, sample rate, channels, etc |
| C[fplAudioSettings](structfpl_audio_settings) | Stores audio settings, such as format, device info, callbacks, backend, etc |
| C[fplColor32](unionfpl_color32) | Defines a 32-bit color in format BGRA |
| C[fplConditionVariable](structfpl_condition_variable) | Stores the condition variable structure |
| C[fplConsoleSettings](structfpl_console_settings) | Stores the title and options for the console |
| C[fplCPUCapabilities](structfpl_c_p_u_capabilities) | Container storing the capabilities of a CPU |
| C[fplCPUIDLeaf](unionfpl_c_p_u_i_d_leaf) | Container representing the 4-registers for a CPU-Leaf (EAX, EBX, ECX, EDX) |
| C[fplDateTime](structfpl_date_time) | Stores a date and time with milliseconds, including the UTC offset |
| C[fplDateTimeCreationResult](structfpl_date_time_creation_result) | Stores the result of a date time creation |
| C[fplDateTimeResult](structfpl_date_time_result) | Stores the components for a date and time, that may be computed from a date time stamp |
| C[fplDisplayInfo](structfpl_display_info) | A struct containing information about a display |
| C[fplDisplayMode](structfpl_display_mode) | A structure containing one set of display mode settings, such as size, refresh rate, etc |
| C[fplDynamicLibraryHandle](structfpl_dynamic_library_handle) | Stores the internal handle to a dynamic library |
| C[fplEndianess](unionfpl_endianess) | Byte-order probe union that overlays a 32-bit integer with its raw bytes |
| C[fplEvent](structfpl_event) | A structure containing event data for all event types (Window, Keyboard, Mouse, etc.) |
| C[fplFileEntry](structfpl_file_entry) | A structure containing the information for a file or directory (name, type, attributes, etc.) |
| C[fplFileHandle](structfpl_file_handle) | The file handle structure |
| C[fplFilePermissions](unionfpl_file_permissions) | FplFilePermissionMasks operator overloads for C++ |
| C[fplFileTimeStamps](structfpl_file_time_stamps) | A structure containing timestamps for creation/access/modify date |
| C[fplGamepadButton](structfpl_gamepad_button) | A structure containing properties for a gamepad button (IsDown, etc.) |
| C[fplGamepadData](structfpl_gamepad_data) | Backend-agnostic snapshot of raw device input that a [fplGamepadMapping](structfpl_gamepad_mapping) operates on |
| C[fplGamepadEvent](structfpl_gamepad_event) | A structure containing gamepad event data (Type, Device, State, etc.) |
| C[fplGamepadInfo](structfpl_gamepad_info) | Read-only description of a controller passed to a [fpl_gamepad_mapping_resolver_callback](group___settings#ga48f84bbce02ab3aa1e3f9d9a6a8db571) at connect time |
| C[fplGamepadInputBinding](structfpl_gamepad_input_binding) | Describes the raw input source bound to one logical FPL gamepad button or axis slot |
| C[fplGamepadMapping](structfpl_gamepad_mapping) | A complete mapping of raw device inputs onto FPL's logical gamepad layout |
| C[fplGamepadSettings](structfpl_gamepad_settings) | Stores the settings for controlling how gamepads are handled |
| C[fplGamepadState](structfpl_gamepad_state) | A structure containing the entire gamepad state, that defines a full gamepad state in XInput/XBox layout |
| C[fplGamepadStates](structfpl_gamepad_states) | A struct containing the full state for all gamepad devices |
| C[fplGraphicsApiSettings](structfpl_graphics_api_settings) | Stores graphics API settings |
| C[fplImageSource](structfpl_image_source) | Stores data for working with an image source |
| C[fplInputBackendMask](structfpl_input_backend_mask) | Bitmask of enabled [fplInputBackendType](group___settings#gac79f2e90e55071ee79ac90fe8e4cf849) values |
| C[fplInputBackendSupport](structfpl_input_backend_support) | Describes the capabilities of a single input backend |
| C[fplInputDevice](structfpl_input_device) | Describes a single input device exposed by some backend |
| C[fplInputDeviceGuid](structfpl_input_device_guid) | A 128-bit identifier uniquely identifying an input device across backends |
| C[fplInputSettings](structfpl_input_settings) | Stores input settings |
| C[fplInternalConditionVariable](unionfpl_internal_condition_variable) | Stores the internal condition variable for any platform |
| C[fplInternalDynamicLibraryHandle](unionfpl_internal_dynamic_library_handle) | Stores the library handle for any platform |
| C[fplInternalFileEntryHandle](unionfpl_internal_file_entry_handle) | FileAttributeFlags operator overloads for C++ |
| C[fplInternalFileHandle](unionfpl_internal_file_handle) | A union containing the internal file handle for any platform |
| C[fplInternalFileRootInfo](structfpl_internal_file_root_info) | A structure containing the internal root file information |
| C[fplInternalMutexHandle](unionfpl_internal_mutex_handle) | Stores the internal mutex handle for any platform |
| C[fplInternalSemaphoreHandle](unionfpl_internal_semaphore_handle) | Stores the internal semaphore handle for any platform |
| C[fplInternalSignalHandle](unionfpl_internal_signal_handle) | Stores the internal signal handle for any platform |
| C[fplInternalThreadHandle](unionfpl_internal_thread_handle) | Stores the thread handle for any platform |
| C[fplKeyboardEvent](structfpl_keyboard_event) | A structure containing keyboard event data (Type, Keycode, Mapped key, etc.) |
| C[fplKeyboardState](structfpl_keyboard_state) | A struct containing the full keyboard state |
| C[fplLogSettings](structfpl_log_settings) | Stores log settings |
| C[fplLogWriter](structfpl_log_writer) | Stores log writer settings |
| C[fplLogWriterConsole](structfpl_log_writer_console) | Log writer flags enumeration operators |
| C[fplLogWriterCustom](structfpl_log_writer_custom) | Stores custom logging properties |
| C[fplMemoryAllocationSettings](structfpl_memory_allocation_settings) | Stores settings for memory allocation usage |
| C[fplMemoryBlock](structfpl_memory_block) | Stores properties that represents any block of memory |
| C[fplMemoryInfos](structfpl_memory_infos) | Stores information about the current memory usage |
| C[fplMemorySettings](structfpl_memory_settings) | Stores memory settings for dynamic and temporary allocations |
| C[fplMouseEvent](structfpl_mouse_event) | A structure containing mouse event data (Type, Button, Position, etc.) |
| C[fplMouseState](structfpl_mouse_state) | A struct containing the full mouse state |
| C[fplMutexHandle](structfpl_mutex_handle) | Stores the mutex handle structure |
| C[fplOpenGLSettings](structfpl_open_g_l_settings) | Stores OpenGL video settings |
| C[fplOSVersionInfos](structfpl_o_s_version_infos) | Stores the version information for the operating system |
| C[fplSemaphoreHandle](structfpl_semaphore_handle) | Stores the semaphore handle structure |
| C[fplSettings](structfpl_settings) | Stores settings, such as window, video, etc |
| C[fplSignalHandle](structfpl_signal_handle) | Stores the signal handle structure |
| C[fplSpecificAudioSettings](unionfpl_specific_audio_settings) | Stores backend-specific audio settings |
| C[fplThreadHandle](structfpl_thread_handle) | Stores the thread handle structure |
| C[fplThreadParameters](structfpl_thread_parameters) | Stores creation parameters for [fplThreadCreateWithParameters()](group___threading#ga02f4f0c966644f8fc5d503b8ad7e6421) |
| C[fplTimestamp](unionfpl_timestamp) | Stores a timestamp, used for delta measurements only |
| C[fplVersionInfo](structfpl_version_info) | Stores version information |
| C[fplVideoBackBuffer](structfpl_video_back_buffer) | A structure containing video backbuffer properties |
| C[fplVideoRect](structfpl_video_rect) | A structure defining a video rectangle's position and size |
| C[fplVideoRequirements](unionfpl_video_requirements) | Stores the video requirements for the desired video backend |
| C[fplVideoRequirementsVulkan](structfpl_video_requirements_vulkan) | Stores the requirements for the Vulkan video backend |
| C[fplVideoSettings](structfpl_video_settings) | Stores video settings such as backend, v-sync, API-settings, etc |
| C[fplVideoSurface](structfpl_video_surface) | Stores the surface properties for the active video backend |
| C[fplVideoSurfaceOpenGL](structfpl_video_surface_open_g_l) | Stores the surface properties for the OpenGL video backend |
| C[fplVideoSurfaceVulkan](structfpl_video_surface_vulkan) | Stores the surface properties for the Vulkan video backend |
| C[fplVideoWindow](unionfpl_video_window) | Stores the video window handles |
| C[fplVulkanSettings](structfpl_vulkan_settings) | Stores Vulkan video settings |
| C[fplWindowCallbacks](structfpl_window_callbacks) | Stores the window callbacks |
| C[fplWindowDropFiles](structfpl_window_drop_files) | A structure containing number and dropped files information |
| C[fplWindowEvent](structfpl_window_event) | A structure containing window event data (Size, Position, etc.) |
| C[fplWindowPosition](structfpl_window_position) | Stores the position of a window |
| C[fplWindowSettings](structfpl_window_settings) | Stores window settings, such as size, title, etc |
| C[fplWindowSize](structfpl_window_size) | Stores the size of a window |
| C[fplX86CPUCapabilities](structfpl_x86_c_p_u_capabilities) | Container storing the capabilities of an x86 CPU |
