# Legacy OpenGL

### Table of Contents

- [Initialize Legacy OpenGL](#section_category_video_legacy_opengl_init)
- [Usage](#section_category_video_legacy_opengl_usage)
  - [Extensions loader](#subsection_category_video_legacy_opengl_usage_extensions)
  - [Presenting your frame](#subsection_category_video_legacy_opengl_usage_present)

# <a name="section_category_video_legacy_opengl_init"></a> Initialize Legacy OpenGL

To initialize a legacy OpenGL (up to GL version 2.1) rendering context you simply set the [fplInitFlags_Video](group___settings#gga293c13e9c1e86f845da8815f01cc254daa2f4e11552d64bfa87c5590d6594b5d4) flag in the [fplPlatformInit()](group___platform#ga363c31ec4f04f13db0590ecf60581383) call and change the video backend type to [fplVideoBackendType_OpenGL](group___settings#ggacb041e380f4f8521a249aa9f4ef3e927adb4fe5ea9855956cf23d64912da1caef) and set the [fplOpenGLSettings::compatibilityFlags](structfpl_open_g_l_settings#ac37a92532cf011b2b3643e39c19da29c) to [fplOpenGLCompatibilityFlags_Legacy](group___settings#gga72169556d1dcb4c1c13928344c65ea38a99c4e6912d263e213cb1b98c88fef625) . This will work in ~99% on all supported platforms - if not please post an issue for that platform/configuration/video-card ;-)

```c
 settings;
(&settings);
 &videoSettings = settings.;

// Forcing the video backend to be legacy OpenGL
videoSettings. = ;
videoSettings.opengl.compatibilityFlags = ;

if ((, &settings)) {
    // ... your code here
}
```

# <a name="section_category_video_legacy_opengl_usage"></a> Usage

## <a name="subsection_category_video_legacy_opengl_usage_extensions"></a> Extensions loader

To use features of OpenGL 1.2 or later you need some sort of an OpenGL extension loader which gives you access to the constants and functions like glMultiTexCoord2f(). For more details please check the modern OpenGL [Extensions loader](page_category_video_modern_opengl#subsection_category_video_modern_opengl_usage_extensions) section.

## <a name="subsection_category_video_legacy_opengl_usage_present"></a> Presenting your frame

Call [fplVideoFlip()](group___video#ga19b956f108b9647b293a6366b0d8b63f) to present the frame to the screen. It is recommended to call this after each draw call of your frame at the end of the main-loop.
