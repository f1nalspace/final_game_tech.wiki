### Table of Contents

- [Creating default settings](#section_category_settings_defaults)
- [Modifying settings](#section_category_settings_modify)
- [Per-subsystem default helpers](#section_category_settings_subdefaults)
- [Querying the active settings](#section_category_settings_current)

FPL is configured through a single [fplSettings](fplSettings-Struct-Reference) structure, which is passed to [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) .

It groups all configuration into one container with a sub-structure for each subsystem:

| Field | Type | Configures |
|---|---|---|
| window | [fplWindowSettings](fplWindowSettings-Struct-Reference) | Window title, size, position, style, callbacks |
| video | [fplVideoSettings](fplVideoSettings-Struct-Reference) | Video backend (OpenGL, Vulkan, Software), vsync |
| audio | [fplAudioSettings](fplAudioSettings-Struct-Reference) | Audio backend, format, device, buffer sizes |
| input | [fplInputSettings](fplInputSettings-Struct-Reference) | Input backends, gamepad detection frequency |
| console | [fplConsoleSettings](fplConsoleSettings-Struct-Reference) | Console subsystem configuration |
| memory | [fplMemorySettings](fplMemorySettings-Struct-Reference) | Custom memory allocator configuration |

# <a name="section_category_settings_defaults"></a> Creating default settings

You should never use an uninitialized [fplSettings](fplSettings-Struct-Reference) structure. FPL provides two ways to obtain a fully populated default configuration.

Use [fplMakeDefaultSettings()](Settings-Configurations#ga2c7886820381ce83a5daab3084181747) to get a settings structure by value:

```c
 settings = ();
```

Or use [fplSetDefaultSettings()](Settings-Configurations#gac8ccc0c564c5f377fe8bc11de5a559f0) to reset an existing structure in place:

```c
 settings;
(&settings);
```

> **Note:** Neither function changes the active settings - they only fill the structure. The settings only take effect when passed to
> 
> [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)
> .

# <a name="section_category_settings_modify"></a> Modifying settings

After creating the defaults, change only the fields you care about, then pass the structure into [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383) .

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

See [Initialization with custom settings](Initialization-Release#section_category_initialization_with_settings) for the full initialization workflow.

# <a name="section_category_settings_subdefaults"></a> Per-subsystem default helpers

If you only want to reset a single subsystem, FPL provides dedicated helper functions:

| Function | Resets |
|---|---|
| [fplSetDefaultWindowSettings()](Settings-Configurations#gaf25bec09ab291fed01f325ad04f33a75) | [fplWindowSettings](fplWindowSettings-Struct-Reference) |
| [fplSetDefaultVideoSettings()](Settings-Configurations#gaf5abead0c2d9f7859647fb36ae0bb5da) | [fplVideoSettings](fplVideoSettings-Struct-Reference) |
| [fplSetDefaultAudioSettings()](Settings-Configurations#ga0bc08cbbebed2aa35381f4701db29e24) | [fplAudioSettings](fplAudioSettings-Struct-Reference) |
| [fplSetDefaultInputSettings()](Settings-Configurations#ga0c7070651511b606097ba00b2d49d2a4) | [fplInputSettings](fplInputSettings-Struct-Reference) |
| [fplSetDefaultConsoleSettings()](Settings-Configurations#gab044ea94189d70efa60509a226ad07fd) | [fplConsoleSettings](fplConsoleSettings-Struct-Reference) |

```c
 videoSettings;
(&videoSettings);
```

# <a name="section_category_settings_current"></a> Querying the active settings

Once the platform is initialized, you can retrieve the currently active configuration by calling [fplGetCurrentSettings()](Settings-Configurations#ga9c6f276be6dc57dac7eadcf4807a6b4a) .

It returns a read-only pointer to the [fplSettings](fplSettings-Struct-Reference) used by FPL.

```c
const  *current = ();
("Window size: %dx%d\n",
    current->.., current->..);
```

> **Note:** Modifying the returned structure has no effect on the running platform. Settings are applied at
> 
> [fplPlatformInit()](Platform-functions#ga363c31ec4f04f13db0590ecf60581383)
> time only.
