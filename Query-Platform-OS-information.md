### Table of Contents

- [Get Current Platform Type/Name](#section_category_platform_type)
- [Query OS Version, Kernel, Distribution etc.](#section_category_platform_os_version)
- [Get current username](#section_category_platform_os_username)

FPL provides a couple of functions for querying operating system or platform information.

# <a name="section_category_platform_type"></a> Get Current Platform Type/Name

Use [fplGetPlatformType()](Platform-functions#ga49aadcfe9d1031818c9cedfe70e02705) to get the current [fplPlatformType](Settings-Configurations#gacd1fb91ca6bc11081b1694e14cae9b04) .

This can be useful to do different operations on different platforms.

Use [fplGetPlatformName()](Platform-functions#gaf721f921d4e1793485e7b0873b92bbe2) to get a string representation for the given [fplPlatformType](Settings-Configurations#gacd1fb91ca6bc11081b1694e14cae9b04) .

```c
 currentPlatform = ();
const char *platformName = (currentPlatform);
("Platform: %s\n", platformName);
```

# <a name="section_category_platform_os_version"></a> Query OS Version, Kernel, Distribution etc.

You can retrieve the version/name of your operating system by calling [fplOSGetVersionInfos()](Operating-system-Infos#ga9987ace368c24cef1720ea68d422dd53) .

See [fplOSVersionInfos](fplOSVersionInfos-Struct-Reference) for more details.

```c
 infos = ;
if ((&infos)) {
    ("Operating system name: %s\n", infos.);
    ("Operating system version: %s.%s.%s.%s\n", infos..major, infos..minor, infos..fix, infos..build);
}
```

# <a name="section_category_platform_os_username"></a> Get current username

Use [fplSessionGetUsername()](Session-Infos#ga34fbed2416eeaa2e43de72f274fa6f2b) to get the username for the current session.

```c
char usernameBuffer[256];
if ((usernameBuffer, (usernameBuffer))) {
    ("Current username: %s\n", usernameBuffer);
}
```
