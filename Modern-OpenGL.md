### Table of Contents

- [Initialize a modern OpenGL Rendering Context](#section_category_video_modern_opengl_init)
- [Usage](#section_category_video_modern_opengl_usage)
  - [Extensions loader](#subsection_category_video_modern_opengl_usage_extensions)
  - [Presenting your frame](#subsection_category_video_modern_opengl_present)
  - [Multisample anti-aliasing (MSAA)](#subsection_category_video_modern_opengl_multisampling)
  - [Debug and no error contexts](#subsection_category_video_modern_opengl_context_flags)
  - [Fallback versions and the legacy fallback](#subsection_category_video_modern_opengl_fallback)
- [Notes](#section_category_video_modern_opengl_notes)

# <a name="section_category_video_modern_opengl_init"></a> Initialize a modern OpenGL Rendering Context

To initialize a modern OpenGL (3.0+) rendering context, you simply set the [fplInitFlags_Video](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254daa2f4e11552d64bfa87c5590d6594b5d4) flag in the [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) call and change the video backend type to [fplVideoBackendType_OpenGL](Settings-Configurations#ggacb041e380f4f8521a249aa9f4ef3e927adb4fe5ea9855956cf23d64912da1caef) and setup the following parameters:

- Set the [fplOpenGLSettings::majorVersion](fplOpenGLSettings-Struct-Reference#abb63768dc9abb753ef28e10681909533) to 3 or higher
- Set the [fplOpenGLSettings::minorVersion](fplOpenGLSettings-Struct-Reference#a149c7a8da6e59acd5210a892065a8fc1) to 0 or higher
- Set the [fplOpenGLSettings::compatibilityFlags](fplOpenGLSettings-Struct-Reference#ac37a92532cf011b2b3643e39c19da29c) to either a [fplOpenGLCompatibilityFlags_Core](Settings-Configurations#gga72169556d1dcb4c1c13928344c65ea38a9fec95849289b0a1a4df9e5b6e5f8fb5) or [fplOpenGLCompatibilityFlags_Compatibility](Settings-Configurations#gga72169556d1dcb4c1c13928344c65ea38adf4f820b23f39ba792f72dd5f3f04a7e)
- Optionally add the [fplOpenGLCompatibilityFlags_Forward](Settings-Configurations#gga72169556d1dcb4c1c13928344c65ea38ad2e94c64a95160ca8cefe9785f3b973f) flag for removing obsolete functions

```c
 settings;
(&settings);
 &videoSettings = settings.;

// Forcing the video backend to be modern OpenGL with Core profile and for GL version 3.3
videoSettings. = ;
videoSettings... = ;
videoSettings... = 3;
videoSettings... = 3;

if ((, &settings)) {
    // ... modern context is ready
}
```

# <a name="section_category_video_modern_opengl_usage"></a> Usage

## <a name="subsection_category_video_modern_opengl_usage_extensions"></a> Extensions loader

To use modern OpenGL, you need some sort of an OpenGL extension loader which gives you access to the constants and functions like glCreateProgram().

You can either use a third-party C/C++ Library for doing that for you or use/write your own OpenGL loader. FPL should work in both ways.

List of tested OpenGL loaders:

- [Final Dynamic OpenGL](https://github.com/f1nalspace/final_game_tech/blob/master/final_dynamic_opengl.h)
- Glew

## <a name="subsection_category_video_modern_opengl_present"></a> Presenting your frame

Call [fplVideoFlip()](Video-functions#ga19b956f108b9647b293a6366b0d8b63f) to present the frame to the screen.

It is recommended to call this after each draw call of your frame at the end of the main-loop.

## <a name="subsection_category_video_modern_opengl_multisampling"></a> Multisample anti-aliasing (MSAA)

In a modern OpenGL context, you can activate multi-sampling-antialiasing (MSAA) to get smooth edges with few performance costs out-of-the-box.

By default, multisampling is disabled. To enable it, you simply set your desired multi-sampling count in [fplOpenGLSettings::multiSamplingCount](fplOpenGLSettings-Struct-Reference#a6d19323c7d78d989f973110875754baf) .

```c
 settings;
(&settings);
 &videoSettings = settings.;

// Forcing the video backend to be modern OpenGL with Core profile and for GL version 3.3
videoSettings. = ;
videoSettings... = ;
videoSettings... = 3;
videoSettings... = 3;

// Use 4x MSAA
videoSettings.opengl.multiSamplingCount = 4;

if ((, &settings)) {
    // ... modern context is ready
}
```

## <a name="subsection_category_video_modern_opengl_context_flags"></a> Debug and no error contexts

Set [fplOpenGLSettings::contextFlags](fplOpenGLSettings-Struct-Reference#a7bfa83fc5f06cfbaea1af630f780a03c) to [fplOpenGLContextFlags_Debug](Settings-Configurations#gga70a1ac20c4e2553f8861f84626201595a61c177d72c168c92c441e71553ad08f1) for a debug context (KHR_debug output) or to [fplOpenGLContextFlags_NoError](Settings-Configurations#gga70a1ac20c4e2553f8861f84626201595a75bd76f6e31f77a3293dc0a4866ab2a2) for a context without error checking.

Both flags exclude each other, FPL then logs an error and requests the debug context only.

A no error context needs WGL_ARB_create_context_no_error or GLX_ARB_create_context_no_error. Without the extension, or when the driver refuses it anyway, the context is created without the flag.

[fplVideoSurfaceOpenGL::contextFlags](fplVideoSurfaceOpenGL-Struct-Reference#af03e03e1a481bf79357feed21d1d83ca) (from [fplGetVideoSurface()](Video-functions#ga27e4503e1559cd73ef2db8beea30c629)) tells which flags the context was requested with.

## <a name="subsection_category_video_modern_opengl_fallback"></a> Fallback versions and the legacy fallback

When the desired version cannot be created, FPL tries the versions in [fplOpenGLSettings::fallbackVersions](fplOpenGLSettings-Struct-Reference#a36862e72e7c618c8114c948ba87fe010) one after another (up to [FPL_MAX_OPENGL_FALLBACK_VERSION_COUNT](Settings-Configurations#gaf4cb90328d76d2d74de52f92eed8cae3), the number is set in [fplOpenGLSettings::fallbackVersionCount](fplOpenGLSettings-Struct-Reference#a5795f2e3237eb70d5db748b4e98af729)).

When none of them works either, FPL keeps a legacy context. Set [fplOpenGLSettings::isLegacyFallbackDisabled](fplOpenGLSettings-Struct-Reference#a81c090251d04f66de614182128354ccc) to let [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) fail with [fplPlatformResultType_FailedVideo](Settings-Configurations#gga2d62d27b8eee7115fa748e8776e1b32ba9f6c6532eaf2c5147b8965afb5848852) instead.

[fplVideoSurfaceOpenGL::versionIndex](fplVideoSurfaceOpenGL-Struct-Reference#a48f456017789d30f4c7f623a0ab33533) tells which version created the context: 0 is the desired version, 1 or higher is fallbackVersions\[versionIndex - 1\] and [FPL_OPENGL_VERSION_INDEX_LEGACY_FALLBACK](Video-functions#ga5a334ffe4eb2c4fe8de172474a00fc06) is the legacy fallback.

```c
 settings;
(&settings);
 *glSettings = &settings...;

// OpenGL 4.6 core with a debug context, else 3.3 core, but never a legacy context
settings.. = ;
glSettings-> = ;
glSettings-> = 4;
glSettings-> = 6;
glSettings-> = ;
glSettings->[0]. = ;
glSettings->[0]. = 3;
glSettings->[0]. = 3;
glSettings-> = 1;
glSettings-> = true;

if ((, &settings)) {
    const  *surface = ();
    bool isGL46 = surface->. == 0;
    // ... modern context is ready
}
```

# <a name="section_category_video_modern_opengl_notes"></a> Notes

FPL does not provide any OpenGL types, prototypes, or functions - it's fully up to the caller how to handle this.

Keep in mind that FPL does not work with platform abstraction libraries like GLFW or GLUT, but GLEW for example will work just fine.
