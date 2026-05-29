### Table of Contents

- [Initialize a modern OpenGL Rendering Context](#section_category_video_modern_opengl_init)
- [Usage](#section_category_video_modern_opengl_usage)
  - [Extensions loader](#subsection_category_video_modern_opengl_usage_extensions)
  - [Presenting your frame](#subsection_category_video_modern_opengl_present)
  - [Multisample anti-aliasing (MSAA)](#subsection_category_video_modern_opengl_multisampling)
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

# <a name="section_category_video_modern_opengl_notes"></a> Notes

FPL does not provide any OpenGL types, prototypes, or functions - it's fully up to the caller how to handle this.

Keep in mind that FPL does not work with platform abstraction libraries like GLFW or GLUT, but GLEW for example will work just fine.
