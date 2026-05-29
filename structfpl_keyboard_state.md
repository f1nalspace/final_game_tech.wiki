# fplKeyboardState Struct Reference

A struct containing the full keyboard state. [More...](#details)

`#include <final_platform_layer.h>`

### <a name="pub-attribs"></a> Data Fields

| Type | Name |
|---|---|
| [fplButtonState](group___input#ga6f21f0adeede3ae52f5191ce765afc0a) | [buttonStatesMapped](#a234ab11d82d7186b92a0d9eeed3bc105) \[[FPL_MAX_KEYBOARD_STATE_COUNT](group___input#ga0f02fed2334fb1333ed7ab7777e15140)\]<br>Mapped button states. |
| [fpl_b32](final__platform__layer_8h#a0cdfe24405fe47870db0f97407ba7f69) | [keyStatesRaw](#ac2bbc5ece25a52d157877bd42c8911f8) \[[FPL_MAX_KEYBOARD_STATE_COUNT](group___input#ga0f02fed2334fb1333ed7ab7777e15140)\]<br>Key states. |
| [fplKeyboardModifierFlags](group___input#gad7f0f4414347fab47a40664c04ad6b1f) | [modifiers](#ab3fe0da0939a82dfe1e98ca66efb9fd6)<br>Modifier flags. |

<a name="details"></a>
## Detailed Description

A struct containing the full keyboard state.

Definition at line [9100](final__platform__layer_8h_source#l09100) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="doc-variable-members"></a>
## Field Documentation

<a name="a234ab11d82d7186b92a0d9eeed3bc105"></a>
## buttonStatesMapped

```c
fplButtonState fplKeyboardState::buttonStatesMapped[FPL_MAX_KEYBOARD_STATE_COUNT]
```

Mapped button states.

Definition at line [9106](final__platform__layer_8h_source#l09106) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ac2bbc5ece25a52d157877bd42c8911f8"></a>
## keyStatesRaw

```c
fpl_b32 fplKeyboardState::keyStatesRaw[FPL_MAX_KEYBOARD_STATE_COUNT]
```

Key states.

Definition at line [9104](final__platform__layer_8h_source#l09104) of file [final_platform_layer.h](final__platform__layer_8h_source).

<a name="ab3fe0da0939a82dfe1e98ca66efb9fd6"></a>
## modifiers

```c
fplKeyboardModifierFlags fplKeyboardState::modifiers
```

Modifier flags.

Definition at line [9102](final__platform__layer_8h_source#l09102) of file [final_platform_layer.h](final__platform__layer_8h_source).

---

The documentation for this struct was generated from the following file:

- [final_platform_layer.h](final__platform__layer_8h_source)
