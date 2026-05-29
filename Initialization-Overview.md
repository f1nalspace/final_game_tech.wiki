### Table of Contents

- [Initialize a video context](#category_video_general_init)
  - [Default video output](#category_video_general_init_default)
  - [Setting the video backend](#category_video_general_init_setting_driver)
- [Enable/Disable Vertical Synchronization](#category_video_general_vsync)
- [Disable unneeded video backends](#category_video_general_disable)
- [Disable all Video Output](#category_video_general_disable_all)
- [Notes](#category_video_general_notes)

# <a name="category_video_general_init"></a> Initialize a video context

To initialize either software or hardware video output, you have to set the [fplInitFlags_Video](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254daa2f4e11552d64bfa87c5590d6594b5d4) flag in the [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) call and ensure that video is not disabled by a preprocessor directive **FPL_NO_VIDEO**.

Also setting the [fplInitFlags_Video](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254daa2f4e11552d64bfa87c5590d6594b5d4) flag ensures that the [fplInitFlags_Window](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b) flag is appended automatically.

## <a name="category_video_general_init_default"></a> Default video output

If you don't specify any settings then the video backend is automatically detected, depending on your operating system and supported hardware and software.

By default, this is most likely legacy OpenGL - which is supported on almost every video card on any OS.

But this is not the recommended way to initialize video output, because you are responsible for handling any video output yourself.

```c
if (()) {
    // ... your code here
}
```

## <a name="category_video_general_init_setting_driver"></a> Setting the video backend

It is recommended to set at least the video backend manually, to ensure that you get either initialized with that backend properly or an error when your configuration is not supported.

You do that by simply setting the [fplVideoBackendType](Settings-Configurations#gacb041e380f4f8521a249aa9f4ef3e927) field in your [fplVideoSettings](fplVideoSettings-Struct-Reference) structure which is included in the [fplSettings](fplSettings-Struct-Reference) structure to the [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) call.

```c
 settings;
(&settings);
 &videoSettings = settings.;

// Forcing the video backend to be OpenGL
videoSettings. = ;

if ((, &settings)) {
    // ... your code here
}
```

# <a name="category_video_general_vsync"></a> Enable/Disable Vertical Synchronization

If you want to enable/disable vertical synchronization you simply set the [fplVideoSettings.isVSync](fplVideoSettings-Struct-Reference#acad8f18965664f22a462a3f4b2e836e7) field respectively.

> **Note:** There is no guarantee that vertical synchronization is supported by your video device or selected backend.

Software video output does not support vertical synchronization!

# <a name="category_video_general_disable"></a> Disable unneeded video backends

To compile out certain video backends, you simply specify the **FPL_NO_VIDEO_\[Name of the video backend\]** preprocessor directive.

But the [fplVideoBackendType](Settings-Configurations#gacb041e380f4f8521a249aa9f4ef3e927) in question is never removed from the enumeration - keep that in mind!

Example (Disable OpenGL video backend):

```c
#define FPL_NO_VIDEO_OPENGL
#define FPL_IMPLEMENTATION
#include <final_platform_layer.h>
```

# <a name="category_video_general_disable_all"></a> Disable all Video Output

To compile out all video output code you define the **FPL_NO_VIDEO** preprocessor directive.

```c
#define FPL_NO_VIDEO
#define FPL_IMPLEMENTATION
#include <final_platform_layer.h>
```

> **Note:** Keep in mind that this is not useful for window-based applications!

If you are writing a console application and don't want any video output whatsoever, set
> 
> **FPL_NO_WINDOW**
> which automatically disables any video devices as well.

# <a name="category_video_general_notes"></a> Notes

Backend types stored in the [fplVideoBackendType](Settings-Configurations#gacb041e380f4f8521a249aa9f4ef3e927) enumeration are not filtered away, even when you disable it by a preprocessor directive!

Keep that in mind when you initialize the video backend.

If needed you can use [fplSetDefaultVideoSettings()](Settings-Configurations#gaf5abead0c2d9f7859647fb36ae0bb5da) to fill in just the default video settings inside the [fplVideoSettings](fplVideoSettings-Struct-Reference) structure.
