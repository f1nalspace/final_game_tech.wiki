Please use the following guidelines for formatting C/C++ code when contributing to any of my "final" projects.

All those are based on Visual Studio 2022 formatting rules for C/C++.

Therefore the structure of this guide matches exactly the C/C++ code style of Visual Studio (Options -> Text Editor > C/C++ > Code Style).

***

# Code Style

## General

- Generated documentation comments style
  - [x] Doxygen (/**)
- [x] Insert existing comment style at the start of new lines when writing comments
- [x] Continue single line comments

## Formatting

### General

- [ ] Automatically indent when i type a tab
- [x] Automatically format statement when i type a;
- [x] Automatically format block when i type a }
- When i paste
  - [x] Do nothing
- [x] Automatically format braces when they are automatically completed
- [x] Enable ClangFormat support
- ClangFormat execution
  - [x] Run ClangFormat for all formatting scenarios
- Default formatting style
  - [x] Visual Studio

### Indentation

- [ ] Indent braces
- Indent each line relative to
  - [x] Beginning of statement
- With parantheses, align new lines when i type them
  - [x] Indent new lines
- [x] In existing code, use the setting for alignment of new lines within parenthesis
- [x] Indent case contents
- [x] Indent case labels
- [ ] Indent braces following a case statement
- [ ] Indent braces of lambdas
- Position of goto labels
  - [x] One indent to the left
- Position of preprocessor directives
  - [x] Move to the leftmost column
- [ ] Indent access specifier
- [x] Indent namespace contents
- [x] Preserve indentation of comments

### New Lines

- Position of Open Braces
  - Position of open braces for namespaces
    - [x] Keep on the same line, but add a space before
  - Position of open braces for types
    - [x] Keep on the same line, but add a space before
  - Position of open braces for functions
    - [x] Keep on the same line, but add a space before
  - Position of open braces for control blocks
    - [x] Keep on the same line, but add a space before
  - Position of open braces for lambdas
    - [x] Keep on the same line, but add a space before
  - Position of open braces for scopes
    - [ ] Place braces on separate lines

- Position of Close Braces
  - [ ] For empty types, move closing braces to the same line as opening brace
  - [ ] For empty function bodies, move closing braces to the same line as opening braces

- Position of Keywords
  - [ ] Place 'catch' and similar keywords on a new line
  - [ ] Place 'else' and similar keywords on a new line
  - [ ] Place 'else' on a new line
  - [ ] Place 'while' in a do-while loop on a new line
