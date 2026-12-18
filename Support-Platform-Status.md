### Table of Contents

- [Supported Architectures](#section_support_status_supported_archs)
- [Supported Platforms](#section_support_status_supported_platforms)
- [Supported Compilers](#section_support_status_supported_compilers)
- [Supported Sub-Platforms](#section_support_status_supported_subplatforms)
- [Known Limitations](#section_support_status_known_limitation)
- [Not Supported](#section_support_status_unsupported)

# <a name="section_support_status_supported_archs"></a> Supported Architectures

- x86 (i586 or higher, i386/i486 are not supported)
- x64
- Arm32 (partially)
- Arm64 (partially)

# <a name="section_support_status_supported_platforms"></a> Supported Platforms

- Windows XP SP3 or higher, functions of Windows Vista or higher are loaded at runtime
  - Windows XP 32 bit: MinGW-w64 with the msvcrt runtime (-mcrtdll=msvcrt-os), or MSVC with the v141_xp toolset
  - MSVC 19.28 or newer (required for C17) cannot build for Windows XP anymore
- Linux 2.6 or higher
- Unix/BSD
- Raspberry Pi (Partially)

# <a name="section_support_status_supported_compilers"></a> Supported Compilers

- MSVC
- GCC
- CLANG
- MinGW-w64, 32 and 64 bit (FPL_Test builds and runs under Wine)
- Intel (untested)
- CC ARM (untested)

# <a name="section_support_status_supported_subplatforms"></a> Supported Sub-Platforms

FPL contains special code blocks which may be shared across platforms.

- STD Strings
- STD Console
- POSIX
- X11

# <a name="section_support_status_known_limitation"></a> Known Limitations

- Some CPU query features not implemented in non-x86 platforms
- No unix gamepad support implemented (fd is planned)
- \[Vulkan\] The debug messenger message-type filter (GENERAL/VALIDATION/PERFORMANCE) is hardcoded to all types - [fplVulkanSettings](fplVulkanSettings-Struct-Reference) only exposes severity filtering, not message-type filtering
- \[Vulkan\] When FPL creates the Vulkan instance itself, [fplVulkanSettings](fplVulkanSettings-Struct-Reference) (appName/engineName/versions/apiVersion) are passed through without validation - invalid values surface later as a raw vkCreateInstance VkResult instead of an early FPL error
- \[Window\] The mouse grab, the relative mouse mode, the keyboard grab and the cursor warp work on the main window only, not on additional windows
- \[X11\] The display resolution and the refresh rate cannot be changed: the size and refresh rate of [fplSetWindowFullscreenSize()](Window-functions#ga873459d22dbf4a753d2b81acbc653134) and of [fplWindowSettings.fullscreenSize](fplWindowSettings-Struct-Reference#a51ae66287792e305c09d9726b988d8e5)/fullscreenRefreshRate are ignored, the window goes fullscreen in the current display mode
- \[Network\] Local sockets need Windows 10 version 1803 or newer, and Windows supports local stream sockets only
- \[Network\] Windows XP has no dual-stack sockets, and waking a blocked receive with [fplNetworkSocketShutdown()](Network-sockets#ga34a6e83b5b5686eda39fb83cf17cb6f5) needs Windows Vista or newer
- \[Network\] A ping needs the group of the process in net.ipv4.ping_group_range on Linux, and root on BSD
- \[Network\] Name resolution and ping always block, there is no asynchronous variant

# <a name="section_support_status_unsupported"></a> Not Supported

- MAC or IOS Platform is not supported, due to lack of hardware/software equipment
