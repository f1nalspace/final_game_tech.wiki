### Table of Contents

- [Polling the window events](#section_category_window_events_polling)
- [Handling the Events](#section_category_window_events_handling)
- [Handle the event data](#section_category_window_events_handle_event_type)
  - [Button states](#subsection_category_window_events_handle_event_buttonstate)
  - [Mouse events](#subsection_category_window_events_handle_event_type_mouse)
  - [Keyboard events](#subsection_category_window_events_handle_event_type_keyboard)
  - [Gamepad events](#subsection_category_window_events_handle_event_type_gamepad)
  - [Window events](#subsection_category_window_events_handle_event_type_window)
- [Ignoring the events](#section_category_window_events_process)
- [Important Notes](#section_category_window_events_inotes)

# <a name="section_category_window_events_polling"></a> Polling the window events

Call [fplPollEvent()](Window-events#ga108ef32f7257fb7f7def9104e14a30d7) in a while-loop inside your actual main-loop with a pointer to a [fplEvent](fplEvent-Struct-Reference) argument to poll the next event from the OS event queue.

Each event is translated into the [fplEvent](fplEvent-Struct-Reference) argument which you can handle or not. If there are no events left, the function returns false.

```c
 currentEvent;
while ((&currentEvent)) {
    // ... Handling the event
}
```

# <a name="section_category_window_events_handling"></a> Handling the Events

Each event has a [fplEvent::type](fplEvent-Struct-Reference#a8d88ff7cfdc3f94204f388712da202d7) field which you can check to read the actual data (Keyboard, Mouse, Window, etc.).

```c
 currentEvent;
while ((&currentEvent)) {
    switch (currentEvent.) {
        case :
        {
            // A window event, like resize, lost/got focus, etc.
            switch (currentEvent.window.) {
                // ...
            }
        } break;
        case :
        {
            // A keyboard event, like key down/up, pressed, etc.
            switch (currentEvent.keyboard.) {
                // ...
            }
        } break;
        case :
        {
            // A mouse event, like mouse button down/up, mouse move, etc.
            switch (currentEvent.mouse.) {
                // ...
            }
        } break;
        case :
        {
            // A gamepad event, like connected/disconnected, state-updated etc.
            switch (currentEvent.gamepad.) {
                // ...
            }
        } break;
    }
}
```

All available event types are stored in the [fplEventType](Window-events#gacec7e6de96579b8bfcd84f8fecc1fb56) enumeration.

# <a name="section_category_window_events_handle_event_type"></a> Handle the event data

All relevant event data are stored in fields that match the lowercase [fplEventType](Window-events#gacec7e6de96579b8bfcd84f8fecc1fb56) name.

Each event structure has another type field to check for the actual type (Key-Down, Mouse-Move, Window-Resize, etc.).

## <a name="subsection_category_window_events_handle_event_buttonstate"></a> Button states

All mouse/keyboard or gamepad button states are described as a [fplButtonState](Input-types-and-functions#ga6f21f0adeede3ae52f5191ce765afc0a).

To detect a non-repeatable button press, you simply compare against [fplButtonState_Press](Input-types-and-functions#gga6f21f0adeede3ae52f5191ce765afc0aa1aa513ffa994272b77cd2118bda31035).

To detect a repeatable button press, you simply compare against [fplButtonState_Repeat](Input-types-and-functions#gga6f21f0adeede3ae52f5191ce765afc0aac7a79bac16ff894760be686cc2c6881a).

To detect a button release, you simply compare against [fplButtonState_Release](Input-types-and-functions#gga6f21f0adeede3ae52f5191ce765afc0aa99a16a0b4e8f700f1d2100d13df454ae).

If you just want to know if a key is pressed or held down, just do a greater-or-equal comparison against [fplButtonState_Press](Input-types-and-functions#gga6f21f0adeede3ae52f5191ce765afc0aa1aa513ffa994272b77cd2118bda31035) and you are golden.

## <a name="subsection_category_window_events_handle_event_type_mouse"></a> Mouse events

Mouse event data are stored in the [fplMouseEvent](fplMouseEvent-Struct-Reference) structure.

A mouse event contains either a single button click/release or a mouse wheel change or a position change.

```c
switch (currentEvent.mouse.) {
    case :
    {
         button = currentEvent.mouse.button;
         state = currentEvent.mouse.buttonState;
        bool buttonDown = state >= ;
        switch (button) {
            case :
            {
                // Left mouse button down/released
            } break;
            case :
            {
                // Middle mouse button down/released
            } break;
            case :
            {
                // Right mouse button down/released
            } break;
        }
    } break;

    case :
    {
        float wheelDelta = currentEvent.mouse.wheelDelta;
        if (wheelDelta < 0.0f) {
            // Mouse-wheel down
        } else if (wheelDelta > 0.0f) {
            // Mouse-wheel up
        }
    } break;

    case :
    {
        float wheelDelta = currentEvent.mouse.wheelDelta;
        if (wheelDelta < 0.0f) {
            // Mouse-wheel left
        } else if (wheelDelta > 0.0f) {
            // Mouse-wheel right
        }
    } break;

    case :
    {
        // The cursor came into the client area, at mouseX and mouseY
    } break;

    case :
    {
        // The cursor left the client area
    } break;

    case :
    {
        int mouseX = currentEvent.mouse.mouseX;
        int mouseY = currentEvent.mouse.mouseY;
        // ... do something with the mouse position
        int movedX = currentEvent.mouse.deltaX;
        int movedY = currentEvent.mouse.deltaY;
        // ... or with the movement since the previous move event
    } break;
}
```

> **Note:** Any mouse button event contains the position of the click as well.

The side buttons of a mouse (back and forward) are
> 
> [fplMouseButtonType_X1](Input-types-and-functions#ggaa049d283866709b2444033d301d52adbacc3631aa8b4d6b059a7aa6ecd8f99233)
> and
> 
> [fplMouseButtonType_X2](Input-types-and-functions#ggaa049d283866709b2444033d301d52adba61bf1c1e2ec79166a265311b718a5a66)
> .

The horizontal wheel (a tilted wheel or a touchpad) has its own event type, so a handler for
> 
> [fplMouseEventType_Wheel](Window-events#gga825990da2e7f0093ff60bf3ca1bcf457a8c1bfd673adf0c4ae2666808137737b9)
> only ever sees the vertical wheel. Several wheel events can come in one frame, add their deltas up. \[X11\] reports whole steps of one, \[Win32\] fractions for smooth wheels.

The enter and leave events come once per crossing of the client area edge and always take turns. The mouse grab and the relative mouse mode keep the cursor inside, the only crossing then is the enter when they pull the cursor in. \[Win32\] has no message for the cursor coming in, the enter event comes with the first move inside the client area.

The delta of a move event is the difference to the previous move event. It is zero for the first move after the cursor entered the window, after the window got the focus back and after
> 
> [fplWarpWindowCursor()](Window-functions#gad5bc6cc73de5cb8de249627e1a048b77)
> , so none of these ever shows up as movement.

When the window loses the focus, every key and mouse button that it still holds as pressed gets a release event before the
> 
> [fplWindowEventType_LostFocus](Window-events#gga0d4a534f85008142221408df6d0f7ffea35d91fb1669de46ac92f83b71b7061a1)
> event. The real release goes to another window, so without it the key would stay pressed and come back as a repeat.

The cursor can be moved (
> 
> [Moving the cursor](Window-style-layout#section_category_window_style_cursor_warp)
> ), kept inside the window (
> 
> [Grabbing the mouse](Window-style-layout#section_category_window_style_cursor_grab)
> ) or hidden and locked for raw movement (
> 
> [Relative mouse mode](Window-style-layout#section_category_window_style_cursor_relative)
> ). In the relative mouse mode the delta is the raw movement of the device, and every mouse event carries the position where the mode started.

## <a name="subsection_category_window_events_handle_event_type_keyboard"></a> Keyboard events

Keyboard event data are stored in the [fplKeyboardEvent](fplKeyboardEvent-Struct-Reference) structure.

You can either check for the original [fplKeyboardEvent::keyCode](fplKeyboardEvent-Struct-Reference#a3068faa09d1d669da0957e6e2c9c43c8) or use the [fplKeyboardEvent.mappedKey](fplKeyboardEvent-Struct-Reference#a6ef0959d9e38c6614910877c97ecd851) field - which is much easier and less error-prone.

Every button event also has the physical key in [fplKeyboardEvent::scanCode](fplKeyboardEvent-Struct-Reference#a851b6e96e66b48eceb89405ba3efd01f), as PC scan code set 1. It does not depend on the keyboard layout and is the same on every platform: the key right of Tab is 0x10, which is Q on a US keyboard and A on a French one.

Extended keys have the prefix 0xE0, like the right Ctrl (0xE01D) and the keypad Enter (0xE01C), and Pause is 0xE11D. Use it for everything that belongs to a place on the keyboard, like WASD movement or passing the keys on to a virtual machine.

```c
switch (currentEvent.keyboard.) {
    case :
    {
         state = currentEvent.keyboard.buttonState;

        // ... Handle the key code
        uint64_t keyCode = currentEvent.keyboard.keyCode;
        if (state >= ) {
            if (keyCode == 65 || keyCode == 97) {
                // Letter A is held down
            }
        }

        // or

        // ... handle the mapped key
         mappedKey = currentEvent.keyboard.mappedKey;
        if (state == ) {
            if (mappedKey == ) {
                // F1 key pressed
            }
        }
    } break;

    case :
    {
        if(currentEvent.keyboard.keyCode > 0 && currentEvent.keyboard.keyCode < 0x10000) {
            // Handle character input
        }
    } break;
}
```

> **Note:** A key without a scan code (some multimedia keys, a key a program sent without one) reports zero. Alt+Print and Ctrl+Pause report the codes of Print (0xE037) and Pause, the keyboard sends its own codes for them, but it is the same key.

\[X11\] The scan code comes from the Linux evdev key code, which the X server reports plus 8.

Media and volume keys (
> 
> [fplKey_MediaPlayPause](Input-types-and-functions#gga9185f280678f06dd64a5d6d675a35a73a2b11b910712cbcd1f03cdbc8b3c0b50c)
> ,
> 
> [fplKey_MediaNextTrack](Input-types-and-functions#gga9185f280678f06dd64a5d6d675a35a73a806edd78d27c228603408be5260f040c)
> ,
> 
> [fplKey_VolumeUp](Input-types-and-functions#gga9185f280678f06dd64a5d6d675a35a73a605fc1155bb03d0e3df19aa56763091c)
> , ...) only reach the window that has the focus. The desktop acts on them as well, a media player in the background may pause too.

\[X11\] Desktops like KDE Plasma and GNOME grab the media and volume keys as global shortcuts, so the window never gets them as normal key events. FPL reads them from XInput2 raw key events while the window has the focus, they arrive anyway then. Without XInput2 2.1 or with FPL_NO_X11_XINPUT2 they only arrive when the desktop does not grab them.

Every physical key has its own pressed state, even when it shares the key code with another one (like the left and right Shift or Enter and the keypad Enter on Win32). Holding both gives two presses and two releases, each with its own scan code.

\[X11\] A dead key and the key that ends its composition (like ^ and then 1 on a German keyboard) give their button events like any other key, the composed text comes as one character input event.

System shortcuts like Alt+Tab or the Super/Win key reach the window only while the keyboard is grabbed (
> 
> [Grabbing the keyboard](Window-style-layout#section_category_window_style_keyboard_grab)
> ). Passing the keys on to a virtual machine is shown in
> 
> [Capturing keyboard and mouse for a virtual machine](Window-style-layout#section_category_window_style_input_capture)
> .

## <a name="subsection_category_window_events_handle_event_type_gamepad"></a> Gamepad events

Gamepad event data are stored in the [fplGamepadEvent](fplGamepadEvent-Struct-Reference) structure.

```c
switch (currentEvent.gamepad.) {
    case :
    {
        // New gamepad device connected
    } break;

    case :
    {
        // Lost connection to a gamepad device
    } break;

    case :
    {
        // State of one controller updated (Buttons, Movement, etc.)
        if (absf(currentEvent.gamepad.leftStickX) > 0) {
            // ... Handle horizontal movement on left stick
        }
        if (currentEvent.gamepad.actionX.isDown) {
            // ... X-Button is held down
        }
    } break;
}
```

## <a name="subsection_category_window_events_handle_event_type_window"></a> Window events

Window event data are stored in the [fplWindowEvent](fplWindowEvent-Struct-Reference) structure.

```c
switch (currentEvent.window.) {
    case :
    {
        uint32_t newWidth = currentEvent.window.width;
        uint32_t newHeight = currentEvent.window.height;
        // ... Window was resized, handle it properly
    } break;

    case fplWindowEventType_GetFocus:
    case :
    {
        // ... Do something when window lost/got focus
    } break;

    case :
    {
        // ... Do something when window was exposed
    } break;

    case :
    {
        // The paths are valid until the next fplWindowUpdate() or fplPollEvents(), copy them to keep them longer
        for (size_t fileIndex = 0; fileIndex < currentEvent.window.dropFiles.fileCount; ++fileIndex) {
            const char *filePath = currentEvent.window.dropFiles.files[fileIndex];
            // ... Do something with a file that was dropped into the window
        }
    } break;

    case :
    case :
    case :
    {
        // ... Do something when window state was changed
    } break;
}
```

# <a name="section_category_window_events_process"></a> Ignoring the events

When you don't care about any events you can simply call [fplPollEvents()](Window-events#gab963a771d8b9c886d6a9ca79fe25b029) to process the events and be done with them.

```c
while (()) {
    ();

    // ... Your code
}
```

# <a name="section_category_window_events_inotes"></a> Important Notes

> **Note:** FPL does not cache the events from the previous update. If you don't handle or cache the event - the data is lost!
