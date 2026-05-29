# Support/Platform Status

### Table of Contents

- [Supported Architectures](#section_support_status_supported_archs)
- [Supported Platforms](#section_support_status_supported_platforms)
- [Supported Compilers](#section_support_status_supported_compilers)
- [Supported Sub-Platforms](#section_support_status_supported_subplatforms)
- [Known Limitations](#section_support_status_known_limitation)
- [Not Supported](#section_support_status_unsupported)

# <a name="section_support_status_supported_archs"></a> Supported Architectures

- x86
- x64
- Arm32 (partially)
- Arm64 (partially)

# <a name="section_support_status_supported_platforms"></a> Supported Platforms

- Windows 7 or higher
- Linux 2.6 or higher
- Unix/BSD
- Raspberry Pi (Partially)

# <a name="section_support_status_supported_compilers"></a> Supported Compilers

- MSVC
- GCC
- CLANG
- Intel (untested)
- MingW32 (untested)
- MingW64 (untested)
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
- \[Vulkan\] The debug messenger message-type filter (GENERAL/VALIDATION/PERFORMANCE) is hardcoded to all types - [fplVulkanSettings](structfpl_vulkan_settings) only exposes severity filtering, not message-type filtering
- \[Vulkan\] When FPL creates the Vulkan instance itself, [fplVulkanSettings](structfpl_vulkan_settings) (appName/engineName/versions/apiVersion) are passed through without validation - invalid values surface later as a raw vkCreateInstance VkResult instead of an early FPL error

# <a name="section_support_status_unsupported"></a> Not Supported

- MAC or IOS Platform is not supported, due to lack of hardware/software equipment
