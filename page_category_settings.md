# Settings & Configuration

### Table of Contents

- [Creating default settings](#section_category_settings_defaults)
- [Modifying settings](#section_category_settings_modify)
- [Per-subsystem default helpers](#section_category_settings_subdefaults)
- [Querying the active settings](#section_category_settings_current)

FPL is configured through a single [fplSettings](structfpl_settings) structure, which is passed to [fplPlatformInit()](group___platform#ga363c31ec4f04f13db0590ecf60581383) . It groups all configuration into one container with a sub-structure for each subsystem:

| Field | Type | Configures |
|---|---|---|
| window | [fplWindowSettings](structfpl_window_settings) | Window title, size, position, style, callbacks |
| video | [fplVideoSettings](structfpl_video_settings) | Video backend (OpenGL, Vulkan, Software), vsync |
| audio | [fplAudioSettings](structfpl_audio_settings) | Audio backend, format, device, buffer sizes |
| input | [fplInputSettings](structfpl_input_settings) | Input backends, gamepad detection frequency |
| console | [fplConsoleSettings](structfpl_console_settings) | Console subsystem configuration |
| memory | [fplMemorySettings](structfpl_memory_settings) | Custom memory allocator configuration |

# <a name="section_category_settings_defaults"></a> Creating default settings

You should never use an uninitialized [fplSettings](structfpl_settings) structure. FPL provides two ways to obtain a fully populated default configuration. Use [fplMakeDefaultSettings()](group___settings#ga2c7886820381ce83a5daab3084181747) to get a settings structure by value:

```c
 settings = ();
```

Or use [fplSetDefaultSettings()](group___settings#gac8ccc0c564c5f377fe8bc11de5a559f0) to reset an existing structure in place:

```c
 settings;
(&settings);
```

> **Note:** Neither function changes the active settings - they only fill the structure. The settings only take effect when passed to
> 
> [fplPlatformInit()](group___platform#ga363c31ec4f04f13db0590ecf60581383)
> .

# <a name="section_category_settings_modify"></a> Modifying settings

After creating the defaults, change only the fields you care about, then pass the structure into [fplPlatformInit()](group___platform#ga363c31ec4f04f13db0590ecf60581383) .

```c
 settings = ();
("My Game", settings.., (settings..));
settings... = 1280;
settings... = 720;

if ((, &settings)) {
    // ...
    ();
}
```

See [Initialization with custom settings](page_category_initialization#section_category_initialization_with_settings) for the full initialization workflow.

# <a name="section_category_settings_subdefaults"></a> Per-subsystem default helpers

If you only want to reset a single subsystem, FPL provides dedicated helper functions:

| Function | Resets |
|---|---|
| [fplSetDefaultWindowSettings()](group___settings#gaf25bec09ab291fed01f325ad04f33a75) | [fplWindowSettings](structfpl_window_settings) |
| [fplSetDefaultVideoSettings()](group___settings#gaf5abead0c2d9f7859647fb36ae0bb5da) | [fplVideoSettings](structfpl_video_settings) |
| [fplSetDefaultAudioSettings()](group___settings#ga0bc08cbbebed2aa35381f4701db29e24) | [fplAudioSettings](structfpl_audio_settings) |
| [fplSetDefaultInputSettings()](group___settings#ga0c7070651511b606097ba00b2d49d2a4) | [fplInputSettings](structfpl_input_settings) |
| [fplSetDefaultConsoleSettings()](group___settings#gab044ea94189d70efa60509a226ad07fd) | [fplConsoleSettings](structfpl_console_settings) |

```c
 videoSettings;
(&videoSettings);
```

# <a name="section_category_settings_current"></a> Querying the active settings

Once the platform is initialized, you can retrieve the currently active configuration by calling [fplGetCurrentSettings()](group___settings#ga9c6f276be6dc57dac7eadcf4807a6b4a) . It returns a read-only pointer to the [fplSettings](structfpl_settings) used by FPL.

```c
const  *current = ();
("Window size: %dx%d\n",
    current->.., current->..);
```

> **Note:** Modifying the returned structure has no effect on the running platform. Settings are applied at
> 
> [fplPlatformInit()](group___platform#ga363c31ec4f04f13db0590ecf60581383)
> time only.
