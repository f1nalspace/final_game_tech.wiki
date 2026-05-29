A structure containing keyboard event data (Type, Keycode, Mapped key, etc.). [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplButtonState](Input-types-and-functions#ga6f21f0adeede3ae52f5191ce765afc0a) | [buttonState](#a97e94c2acbf228ded466b517ae1fa32f)<br>Button state. |
| uint64_t | [keyCode](#a3068faa09d1d669da0957e6e2c9c43c8)<br>Raw ASCII key code or 32-bit Unicode for text input. |
| [fplKey](Input-types-and-functions#ga9185f280678f06dd64a5d6d675a35a73) | [mappedKey](#a6ef0959d9e38c6614910877c97ecd851)<br>Mapped key. |
| [fplKeyboardModifierFlags](Input-types-and-functions#gad7f0f4414347fab47a40664c04ad6b1f) | [modifiers](#ab32f944aa62b71e85e3e2584460265fe)<br>Keyboard modifiers. |
| [fplKeyboardEventType](Window-events#gaad20f6a9ecfc1a5d64ab5e9ba5a562db) | [type](#a64cc5dd0a94e3a9eec6922365d9bd638)<br>Keyboard event type. |

<a name="details"></a>
## Detailed Description

A structure containing keyboard event data (Type, Keycode, Mapped key, etc.).

Definition at line [9771](final-platform-layer-h#l09771) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a97e94c2acbf228ded466b517ae1fa32f"></a>
## buttonState

```c
fplButtonState fplKeyboardEvent::buttonState
```

Button state.

Definition at line [9779](final-platform-layer-h#l09779) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a3068faa09d1d669da0957e6e2c9c43c8"></a>
## keyCode

```c
uint64_t fplKeyboardEvent::keyCode
```

Raw ASCII key code or 32-bit Unicode for text input.

Definition at line [9773](final-platform-layer-h#l09773) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a6ef0959d9e38c6614910877c97ecd851"></a>
## mappedKey

```c
fplKey fplKeyboardEvent::mappedKey
```

Mapped key.

Definition at line [9781](final-platform-layer-h#l09781) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ab32f944aa62b71e85e3e2584460265fe"></a>
## modifiers

```c
fplKeyboardModifierFlags fplKeyboardEvent::modifiers
```

Keyboard modifiers.

Definition at line [9777](final-platform-layer-h#l09777) of file [final_platform_layer.h](final-platform-layer-h).

<a name="a64cc5dd0a94e3a9eec6922365d9bd638"></a>
## type

```c
fplKeyboardEventType fplKeyboardEvent::type
```

Keyboard event type.

Definition at line [9775](final-platform-layer-h#l09775) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
