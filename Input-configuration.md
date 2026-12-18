### Table of Contents

- [Overview](#section_category_input_config_overview)
- [Selecting input sources via init flags](#section_category_input_config_initflags)
- [Selecting input backends](#section_category_input_config_backends)
- [Enumerating input devices](#section_category_input_config_devices)
- [Using input without a window](#section_category_input_config_no_window)
- [Controller detection frequency](#section_category_input_config_param_gamepad_detection_frequency)
- [Disable input events](#section_category_input_config_param_disabledevents)
- [Compile-time switches](#section_category_input_config_compile_switches)
- [Initialize to default settings](#section_category_input_config_default)

# <a name="section_category_input_config_overview"></a> Overview

The input subsystem is split into three independent sources - **Keyboard**, **Mouse** and **Gamepad** - and into multiple backends per platform (XInput, Win32 keyboard/mouse, X11 keyboard/mouse, Linux Joystick, etc.).

Sources are selected through the [fplInitFlags](Settings-Configurations#ga293c13e9c1e86f845da8815f01cc254d) passed to [fplPlatformInit](Platform-functions#ga363c31ec4f04f13db0590ecf60581383), while backends are selected through the [fplInputSettings](fplInputSettings-Struct-Reference) structure or compiled out via preprocessor switches.

Input can be used with or without a window. When no window is present, the backends operate in detached mode and the application drives the subsystem itself - see [Using input without a window](#section_category_input_config_no_window).

# <a name="section_category_input_config_initflags"></a> Selecting input sources via init flags

Each input source has its own flag in [fplInitFlags](Settings-Configurations#ga293c13e9c1e86f845da8815f01cc254d) :

- [fplInitFlags_Keyboard](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da2784b83459ea048b61ab9677563fc367)
- [fplInitFlags_Mouse](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da112aba4a33d19255a236b8d069935f7e)
- [fplInitFlags_Gamepad](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da30df3e6c2015ed3459778de61a5deab9)

The composite [fplInitFlags_Input](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254daaf7a0dcd15148cf792c916a53f59bdb6) is the bitwise OR of all three. [fplInitFlags_All](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da1efcac3983d042db1f6266af67535a71) also enables every input source.

[fplInitFlags_Window](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b) implies [fplInitFlags_Keyboard](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da2784b83459ea048b61ab9677563fc367) and [fplInitFlags_Mouse](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da112aba4a33d19255a236b8d069935f7e), so windowed applications keep working without changes. Gamepads must always be requested explicitly with [fplInitFlags_Gamepad](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da30df3e6c2015ed3459778de61a5deab9).

```c
// Console-only application that polls a gamepad
 settings;
(&settings);
if ((, &settings)) {
    // ...
}
```

# <a name="section_category_input_config_backends"></a> Selecting input backends

A backend is a concrete implementation that talks to the operating system (XInput, /dev/input/jsX, X11, etc.). Several backends can be active at once - for example XInput and DirectInput cover different gamepad classes on Windows.

By default all backends compiled into the build are enabled. To restrict which backends are used at runtime, populate [fplInputSettings::enabledBackends](fplInputSettings-Struct-Reference#a3f4b9b602e4378dd918b71b1e0edeb6c) with [fplInputBackendMaskEnable](Settings-Configurations#gac387c758bb8ac9694a73c0eaf48cb55a) / [fplInputBackendMaskDisable](Settings-Configurations#ga4a553b9ebc3a77a9f7e878e7aa808463) :

```c
 settings;
(&settings);
 *backends = &settings..;

// Use only XInput for gamepads
 *backends = (){0};
(backends, );
(backends, );

if ((, &settings)) {
    // ...
}
```

Bits for backends that are not compiled in (or not supported on the current platform) are silently ignored at init time.

To inspect which backends the build supports use [fplGetInputBackendSupport](Input-types-and-functions#gaa977aee50d8dc6d587446d4a1e1ac0aa) :

```c
 supports[16];
uint32_t count = (supports, (supports));
for (uint32_t i = 0; i < count; ++i) {
    // supports[i].name, supports[i].type, supports[i].supportedSources, ...
}
```

A single backend descriptor can be looked up via [fplGetInputBackendSupportByType](Input-types-and-functions#gad4fe1de078fb8ce3f9ebf5c135cbafba).

# <a name="section_category_input_config_devices"></a> Enumerating input devices

After [fplPlatformInit](Platform-functions#ga363c31ec4f04f13db0590ecf60581383), the input subsystem maintains a list of devices visible to all enabled backends. Use [fplGetInputDevices](Input-types-and-functions#gad19cbacdb9b0718caabdeac505703cee) to enumerate them, optionally filtered by source:

```c
 devices[];
uint32_t count = (, devices, (devices));
for (uint32_t i = 0; i < count; ++i) {
     *dev = &devices[i];
    // dev->name, dev->backend, dev->connection, dev->state.gamepad, ...
}
```

Each device exposes a stable [fplInputDeviceGuid](fplInputDeviceGuid-Struct-Reference) that survives reconnects on the same backend slot. Use [fplFindInputDevice](Input-types-and-functions#ga5ddf5a0af23414f3234210b78a3348e8) to look up a single device by GUID later.

Convenience wrappers [fplGetKeyboardDevices](Input-types-and-functions#gaf70109b7cad0f2ce59f33edb78c0ef41), [fplGetMouseDevices](Input-types-and-functions#gaccfba437722b033ff1bfdaae3ecf6ace), [fplGetGamepadDevices](Input-types-and-functions#ga6790cc9d780709ee1067b42549aa0bcc) return only devices of the requested source type.

# <a name="section_category_input_config_no_window"></a> Using input without a window

When [fplInitFlags_Window](Settings-Configurations#gga293c13e9c1e86f845da8815f01cc254da7879628f0f9baec9366b3cda11d7e16b) is not set (or [fplInputSettings::detachFromWindow](fplInputSettings-Struct-Reference#a02d0e3777d438d2f6d9c6db7fbc79035) is enabled), the keyboard and mouse backends initialize in detached mode and poll the global input state:

- On Windows the Win32 backend polls the keys with GetAsyncKeyState() and the cursor with GetCursorPos() in screen coordinates. No raw input is registered. Only the raw key states ([fplKeyboardState::keyStatesRaw](fplKeyboardState-Struct-Reference#ac2bbc5ece25a52d157877bd42c8911f8)) and the modifiers are filled, the mapped button states stay released.
- On Linux the X11 backend opens its own Display connection and polls the keys with XQueryKeymap() and the cursor relative to the root window with XQueryPointer().

Without a window, keyboard and mouse are available by polling only ([fplPollKeyboardState](Input-types-and-functions#ga851f0ff6e1d610720448215ab8214415), [fplPollMouseState](Input-types-and-functions#ga40c1f514d32cd8738da11c44e77f4710)), there are no keyboard or mouse events. Events come from the gamepads only.

The application is responsible for driving the subsystem each frame, since there is no window event loop. Either of the following works:

- Call [fplUpdateInputDevices](Input-types-and-functions#gadd1d5c8312f46b8f17cc514d86755cc3) once per frame; gamepad connect/disconnect/state events are pushed to the internal event queue and polled state is refreshed.
- Call [fplPollEvent](Window-events#ga108ef32f7257fb7f7def9104e14a30d7) / [fplPollEvents](Window-events#gab963a771d8b9c886d6a9ca79fe25b029) in a loop - they call into the input system internally when no window is present.

```c
while (running) {
    ();

     pads;
    if ((&pads)) {
        // ...
    }
    (16);
}
```

See the `FPL_ConsoleInput` demo for a complete `FPL_NO_WINDOW` example.

# <a name="section_category_input_config_param_gamepad_detection_frequency"></a> Controller detection frequency

Use [fplGamepadSettings::detectionFrequency](fplGamepadSettings-Struct-Reference#ad27ec229a48f0272cd8eeab4df562fcf) (accessed via [fplInputSettings::gamepad](fplInputSettings-Struct-Reference#acbc14c7e68945ac4ec6883331c40b204)) to change the frequency (in milliseconds) at which gamepad backends scan for newly connected or removed controllers.

Setting this to zero forces a scan every frame, which is not recommended due to its cost. The default value is suitable for most games.

# <a name="section_category_input_config_param_disabledevents"></a> Disable input events

Set [fplInputSettings::disabledEvents](fplInputSettings-Struct-Reference#a99ce4a7d960929a39e9c8649a87ff436) to **true** to suppress all input events. Polling functions like [fplPollKeyboardState](Input-types-and-functions#ga851f0ff6e1d610720448215ab8214415), [fplPollMouseState](Input-types-and-functions#ga40c1f514d32cd8738da11c44e77f4710) and [fplPollGamepadStates](Input-types-and-functions#ga1bc15798e3128e01cdcf09d0f1f0d567) continue to work regardless of this flag.

# <a name="section_category_input_config_compile_switches"></a> Compile-time switches

Define `FPL_NO_INPUT` before the implementation include to remove the entire input subsystem. To remove a single backend without disabling the rest, define one of:

- `FPL_NO_INPUT_XINPUT`
- `FPL_NO_INPUT_DINPUT`
- `FPL_NO_INPUT_WIN32`
- `FPL_NO_INPUT_X11`
- `FPL_NO_INPUT_LINUX_JOYSTICK`

See [Compiler Options](Compiler-Options) for the full list.

# <a name="section_category_input_config_default"></a> Initialize to default settings

If needed you can use [fplSetDefaultInputSettings](Settings-Configurations#ga0c7070651511b606097ba00b2d49d2a4) to reset the [fplInputSettings](fplInputSettings-Struct-Reference) structure to a default state.

You don't have to use this call if you have already initialized the [fplSettings](fplSettings-Struct-Reference) structure via [fplMakeDefaultSettings](Settings-Configurations#ga2c7886820381ce83a5daab3084181747) or [fplSetDefaultSettings](Settings-Configurations#gac8ccc0c564c5f377fe8bc11de5a559f0).
