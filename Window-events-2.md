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
            switch (currentEvent..) {
                // ...
            }
        } break;
        case :
        {
            // A keyboard event, like key down/up, pressed, etc.
            switch (currentEvent..) {
                // ...
            }
        } break;
        case :
        {
            // A mouse event, like mouse button down/up, mouse move, etc.
            switch (currentEvent..) {
                // ...
            }
        } break;
        case :
        {
            // A gamepad event, like connected/disconnected, state-updated etc.
            switch (currentEvent..) {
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
switch (currentEvent..) {
    case :
    {
         button = currentEvent..button;
         state = currentEvent..;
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
        float wheelDelta = currentEvent..;
        if (wheelDelta < 0.0f) {
            // Mouse-wheel down
        } else if (wheelDelta > 0.0f) {
            // Mouse-wheel up
        }
    } break;

    case :
    {
        int mouseX = currentEvent..;
        int mouseY = currentEvent..;
        // ... do something with the mouse position
    } break;
}
```

> **Note:** Any mouse button event contains the position of the click as well.

## <a name="subsection_category_window_events_handle_event_type_keyboard"></a> Keyboard events

Keyboard event data are stored in the [fplKeyboardEvent](fplKeyboardEvent-Struct-Reference) structure.

You can either check for the original [fplKeyboardEvent::keyCode](fplKeyboardEvent-Struct-Reference#a3068faa09d1d669da0957e6e2c9c43c8) or use the [fplKeyboardEvent.mappedKey](fplKeyboardEvent-Struct-Reference#a6ef0959d9e38c6614910877c97ecd851) field - which is much easier and less error-prone.

```c
switch (currentEvent..) {
    case fplKeyboardEventType_KeyButton:
    {
         state = currentEvent..;

        // ... Handle the key code
        uint64_t keyCode = currentEvent..;
        if (state >= fplButtonState_Pressed) {
            if (keyCode == 65 || keyCode == 97) {
                // Letter A is held down
            }
        }

        // or

        // ... handle the mapped key
         mappedKey = currentEvent..;
        if (state == fplButtonState_Released) {
            if (mappedKey == ) {
                // F1 key pressed
            }
        }
    } break;

    case fplKeyboardEventType_CharInput:
    {
        if(currentEvent.. > 0 && event.keyboard.keyCode < 0x10000) {
            // Handle character input
        }
    } break;
}
```

## <a name="subsection_category_window_events_handle_event_type_gamepad"></a> Gamepad events

Gamepad event data are stored in the [fplGamepadEvent](fplGamepadEvent-Struct-Reference) structure.

```c
switch (currentEvent..) {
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
        if (absf(currentEvent..leftStickX) > 0) {
            // ... Handle horizontal movement on left stick
        }
        if (currentEvent..actionX.isDown) {
            // ... X-Button is held down
        }
    } break;
}
```

## <a name="subsection_category_window_events_handle_event_type_window"></a> Window events

Window event data are stored in the [fplWindowEvent](fplWindowEvent-Struct-Reference) structure.

```c
switch (currentEvent..) {
    case :
    {
        uint32_t newWidth = currentEvent..width;
        uint32_t newHeight = currentEvent..height;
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

    case fplWindowEventType_DropSingleFile:
    {
        const char *filePath = ev.window.dropFiles.single.filePath;
        // ... Do something when window got a single file dropped into it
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
