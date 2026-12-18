A struct containing the full keyboard state. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplButtonState](Input-types-and-functions#ga6f21f0adeede3ae52f5191ce765afc0a) | [buttonStatesMapped](#a234ab11d82d7186b92a0d9eeed3bc105) \[[FPL_MAX_KEYBOARD_STATE_COUNT](Input-types-and-functions#ga0f02fed2334fb1333ed7ab7777e15140)\]<br>Mapped button states. |
| [fpl_b32](final-platform-layer-h-File-Reference#a0cdfe24405fe47870db0f97407ba7f69) | [keyStatesRaw](#ac2bbc5ece25a52d157877bd42c8911f8) \[[FPL_MAX_KEYBOARD_STATE_COUNT](Input-types-and-functions#ga0f02fed2334fb1333ed7ab7777e15140)\]<br>Key states. |
| [fplKeyboardModifierFlags](Input-types-and-functions#gad7f0f4414347fab47a40664c04ad6b1f) | [modifiers](#ab3fe0da0939a82dfe1e98ca66efb9fd6)<br>Modifier flags. |

<a name="details"></a>
## Detailed Description

A struct containing the full keyboard state.

Definition at line [10240](final-platform-layer-h#l10240) of file [final_platform_layer.h](final-platform-layer-h).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a234ab11d82d7186b92a0d9eeed3bc105"></a>
## buttonStatesMapped

```c
fplButtonState fplKeyboardState::buttonStatesMapped[FPL_MAX_KEYBOARD_STATE_COUNT]
```

Mapped button states.

Definition at line [10246](final-platform-layer-h#l10246) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ac2bbc5ece25a52d157877bd42c8911f8"></a>
## keyStatesRaw

```c
fpl_b32 fplKeyboardState::keyStatesRaw[FPL_MAX_KEYBOARD_STATE_COUNT]
```

Key states.

Definition at line [10244](final-platform-layer-h#l10244) of file [final_platform_layer.h](final-platform-layer-h).

<a name="ab3fe0da0939a82dfe1e98ca66efb9fd6"></a>
## modifiers

```c
fplKeyboardModifierFlags fplKeyboardState::modifiers
```

Modifier flags.

Definition at line [10242](final-platform-layer-h#l10242) of file [final_platform_layer.h](final-platform-layer-h).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final-platform-layer-h)
