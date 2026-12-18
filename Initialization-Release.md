### Table of Contents

- [Include the Library](#section_category_initialization_include)
- [Entry Point](#section_category_initialization_entrypoint)
- [Initialization with default settings](#section_category_initialization_simple)
- [Initialization with custom settings](#section_category_initialization_with_settings)
- [Releasing the Platform](#section_category_initialization_release)
- [Result/Error checking](#section_category_initialization_result)
- [Tips](#section_category_initialization_tips)

# <a name="section_category_initialization_include"></a> Include the Library

In one of your C/C++ translation units include this:

```c
#define FPL_IMPLEMENTATION
#include "final_platform_layer.h"
```

You can then include this file in any other C/C++ source or header file as you would with any other header file.

# <a name="section_category_initialization_entrypoint"></a> Entry Point

Simply provide the typical main entry point:

```c
int main(int argc, char **argv) {
    // code goes here
}
```

# <a name="section_category_initialization_simple"></a> Initialization with default settings

Call [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) (inside the main [Entry Point](#section_category_initialization_entrypoint)) and provide the desired [fplInitFlags](Settings-Configurations#ga293c13e9c1e86f845da8815f01cc254d) and [fpl_null](final-platform-layer-h-File-Reference#a5802229fe609da01bab950248671c0ef) as arguments, to initialize FPL with default settings.

```c
int main(int argc, char **argv) {
    // With defaults (Window, Video, Audio)
    (, );

    // Only audio
    (, );

    // Only window and audio
    ( | , );

    return 0;
}
```

It is recommended to always pass a pointer to a [fplSettings](fplSettings-Struct-Reference) structure, but you can leave it as [fpl_null](final-platform-layer-h-File-Reference#a5802229fe609da01bab950248671c0ef) as well.

Call [fplSetDefaultSettings()](Settings-Configurations#gac8ccc0c564c5f377fe8bc11de5a559f0) with a pointer to your local settings container to initialize the settings container with default values.

# <a name="section_category_initialization_with_settings"></a> Initialization with custom settings

Call [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) (inside the main [Entry Point](#section_category_initialization_entrypoint)) and provide the desired [fplInitFlags](Settings-Configurations#ga293c13e9c1e86f845da8815f01cc254d) and a pointer to [fplSettings](fplSettings-Struct-Reference) argument to initialize FPL with custom settings.

```c
// Overwrite settings
 settings;
(&settings);

// or
 settings = ();

// change the settings here

(, &settings);
```

# <a name="section_category_initialization_release"></a> Releasing the Platform

Call [fplPlatformRelease()](Platform-functions#gab7c4dbe38171030081703f71f777f9bd) when you are done. This will release all internal resources.

All threads you created with [fplThreadCreate()](Threading-and-synchronizations-routines#ga983dbbdf5c5fa3a731402d7b7573690d) must have ended before, e.g. by [fplThreadWaitForAll()](Threading-and-synchronizations-routines#ga98b948cb3c83fdd50a89b76634bba3c1).

Threads that still run are waited for up to one second, after that their thread slots are kept and not freed, and a warning is logged.

```c
();
```

# <a name="section_category_initialization_result"></a> Result/Error checking

There is no guarantee that [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) will always work with the [fplSettings](fplSettings-Struct-Reference) you specified, maybe the audio device does not support a sample rate of 1337 kHz or your video card does not support OpenGL version 3.7 - who knows.

Therefore, you should always check the result using [fplGetPlatformResult()](Platform-functions#gadbe280d36f4dc5495b041acb4c0bd027) !

This returns a [fplPlatformResultType](Settings-Configurations#ga2d62d27b8eee7115fa748e8776e1b32b) enum which is [fplPlatformResultType_Success](Settings-Configurations#gga2d62d27b8eee7115fa748e8776e1b32ba3b9561ff208750be58acf342200d4ccf) when initialization succeeded.

Also, you should release the platform only when initialization was successful!

If something goes wrong the remaining resources are already cleaned up by FPL automatically.

Also, you should use [fplGetLastError()](Error-Handling#gab38a001e602177b8463df215bff5e779) to print out the actual error when the initialization fails!

**Very bad:** (But will work)

```c
(, );

// your code here

();
```

**Bad:** (But will work)

```c
if ((, )) {
    // your code here
}
();
```

**Good:**

```c
if ((, )) {
    // your code here
    ();
}
```

**Better:**

```c
if ((, )) {
    // your code here
    ();
} else {
    const char *errStr = ();
    ("FPL-ERROR: %s\n", errStr);
}
```

**Much better:**

```c
if ((, )) {
    // your code here
    ();
} else {
     initResult = ();
    const char *initResultStr = (initResult);
    const char *errStr = ();
    ("FPL-ERROR[%s]: %s\n", initResultStr, errStr);
}
```

See the [Error handling](Error-handling-2) page for more details about error handling.

# <a name="section_category_initialization_tips"></a> Tips

After releasing FPL you can call [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) again if needed - for example: Finding the proper audio device, Testing for OpenGL compatibility, etc. may require you to call [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) and [fplPlatformRelease()](Platform-functions#gab7c4dbe38171030081703f71f777f9bd) multiple times.

For more details see [Getting started](Getting-started)

Optionally you can use [fplMakeDefaultSettings](Settings-Configurations#ga2c7886820381ce83a5daab3084181747) to create a default filled [fplSettings](fplSettings-Struct-Reference) structure, which can be directly used for [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)

If needed you can get the currently used [fplSettings](fplSettings-Struct-Reference) configuration by calling [fplGetCurrentSettings()](Settings-Configurations#ga9c6f276be6dc57dac7eadcf4807a6b4a)
