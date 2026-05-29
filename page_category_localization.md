# Query Locale information

### Table of Contents

- [Querying a locale](#section_category_localization_query)

FPL provides a couple of functions for querying the currently configured locale. A locale is written into a caller-provided string buffer in a format described by the [fplLocaleFormat](group___localization#ga1718e8250860f1102172c2de816af8b8) enumeration. Currently the only supported format is [fplLocaleFormat_ISO639](group___localization#gga1718e8250860f1102172c2de816af8b8a6607d77f1817e964460a761210fe2896), which produces ISO-639 strings like en-US or de-DE.

# <a name="section_category_localization_query"></a> Querying a locale

FPL distinguishes three kinds of locale:

| Function | Returns the locale of |
|---|---|
| [fplGetUserLocale()](group___localization#gac0100ca1ec427ce4eb57f43588dd7439) | The current user account |
| [fplGetSystemLocale()](group___localization#gaf450349b19173115683fb0b6ca611edd) | The operating system / system-wide setting |
| [fplGetInputLocale()](group___localization#ga9199cdfb6fbee37b34eb8db6098d63dc) | The active keyboard / input layout |

All three functions share the same signature - pass the desired [fplLocaleFormat](group___localization#ga1718e8250860f1102172c2de816af8b8), a destination buffer and its maximum length. They return the number of characters written, excluding the null terminator.

```c
char localeBuffer[16];

// Query the current user locale, e.g. "en-US"
if ((, localeBuffer, (localeBuffer)) > 0) {
    ("User locale: %s\n", localeBuffer);
}

// Query the system locale
if ((, localeBuffer, (localeBuffer)) > 0) {
    ("System locale: %s\n", localeBuffer);
}

// Query the input/keyboard locale
if ((, localeBuffer, (localeBuffer)) > 0) {
    ("Input locale: %s\n", localeBuffer);
}
```

> **Note:** A return value of zero means the locale could not be determined or the buffer was too small.
