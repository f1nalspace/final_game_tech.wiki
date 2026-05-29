### Table of Contents

- [Overview](#section_category_input_polling_overview)
  - [Disable Input-Events](#subsection_category_input_polling_disableevents)
  - [Keyboard](#subsection_category_input_polling_keyboard)
  - [Gamepad](#subsection_category_input_polling_gamepad)
  - [Mouse](#subsection_category_input_polling_mouse)
  - [Tips](#subsection_category_input_polling_tips)
  - [Polling without a window](#subsection_category_input_polling_no_window)

# <a name="section_category_input_polling_overview"></a> Overview

FPL supports manual polling of input states for Keyboard/Gamepad/Mouse as well.

## <a name="subsection_category_input_polling_disableevents"></a> Disable Input-Events

If you only use polling to get your input states, you should disable the input-events entirely.

This is done by simply setting the [fplInputSettings::disabledEvents](fplInputSettings-Struct-Reference#a99ce4a7d960929a39e9c8649a87ff436) to "1" in your [fplSettings](fplSettings-Struct-Reference) structure.

## <a name="subsection_category_input_polling_keyboard"></a> Keyboard

Use [fplPollKeyboardState](Input-types-and-functions#ga851f0ff6e1d610720448215ab8214415) to poll the current keyboard state.

This state contains all the raw/mapped button states and the modifier states.

```c
 keyboardState;
if ((&keyboardState)) {
    if (keyboardState.[] >= ) {
        // Spacebar pressed
    }
}
```

See [fplKeyboardState](fplKeyboardState-Struct-Reference) for more details.

## <a name="subsection_category_input_polling_gamepad"></a> Gamepad

Use [fplPollGamepadStates](Input-types-and-functions#ga1bc15798e3128e01cdcf09d0f1f0d567) to poll the current states for all connected game controllers.

This state contains all the buttons, digital-pad, the left/right stick position + trigger, etc.

```c
 gamepadStates;
if ((&gamepadStates)) {
    for (int index = 0; index < (gamepadStates.); ++index) {
         *gamepadState = gamepadStates. + index;
        // ... do something with the gamepad state
    }
}
```

See [fplGamepadStates](fplGamepadStates-Struct-Reference) for more details.

> **Note:** use
> 
> [fplGamepadState::isConnected](fplGamepadState-Struct-Reference#a3e908d1921955f29be07da1e293dc5ca)
> to check if the gamepad is connected or not.

## <a name="subsection_category_input_polling_mouse"></a> Mouse

Use [fplPollMouseState](Input-types-and-functions#ga40c1f514d32cd8738da11c44e77f4710) to poll the current mouse state.

This state contains the state of all the buttons (Left, Right, Middle) and the position in pixels coordinates.

```c
 mouseState;
if ((&mouseState)) {
    int mousePosX = mouseState.;
    int mousePosY = mouseState.;
    if (mouseState.[] >= fplButtonState_Pressed) {
        // Left mouse button down
    }
}
```

See [fplMouseState](fplMouseState-Struct-Reference) for more details.

## <a name="subsection_category_input_polling_tips"></a> Tips

> **Note:** You can always use all those polling functions, regardless of the
> 
> [fplInputSettings::disabledEvents](fplInputSettings-Struct-Reference#a99ce4a7d960929a39e9c8649a87ff436)
> field!

## <a name="subsection_category_input_polling_no_window"></a> Polling without a window

When the application runs without a window (`FPL_NO_WINDOW` or [fplInputSettings::detachFromWindow](fplInputSettings-Struct-Reference#a02d0e3777d438d2f6d9c6db7fbc79035)), the input subsystem is not driven by a window event loop. Call [fplUpdateInputDevices](Input-types-and-functions#gadd1d5c8312f46b8f17cc514d86755cc3) once per frame to refresh cached state and dispatch gamepad connect/disconnect events. [fplPollEvent](Window-events#ga108ef32f7257fb7f7def9104e14a30d7) and [fplPollEvents](Window-events#gab963a771d8b9c886d6a9ca79fe25b029) also work in this mode and drive the input subsystem internally.

See [Using input without a window](Input-configuration#section_category_input_config_no_window) for a full example.
