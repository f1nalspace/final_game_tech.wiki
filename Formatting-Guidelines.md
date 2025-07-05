Please use the following guidelines for formatting C/C++ code when contributing to any of my "final" projects.

All those are based on Visual Studio 2022 formatting rules for C/C++.

Therefore the structure of this guide matches exactly the C/C++ code style of Visual Studio (Options -> Text Editor > C/C++ > Code Style).

***

# Code Style

## General

- Generated documentation comments style
  - [ ] None
  - [ ] XML Doc Comments
  - [ ] Doxygen (///)
  - [x] Doxygen (/**)
  - [ ] Doxygen (/*!)
  - [ ] Doxygen (//!)
- [x] Insert existing comment style at the start of new lines when writing comments
- [x] Continue single line comments

## Formatting

### General

- [ ] Automatically indent when i type a tab
- [x] Automatically format statement when i type a;
- [x] Automatically format block when i type a }
- When i paste
  - [ ] Indent and format
  - [ ] Indent, but not format
  - [x] Do nothing
- [x] Automatically format braces when they are automatically completed
- [x] Enable ClangFormat support
- ClangFormat execution
  - [x] Run ClangFormat for all formatting scenarios
  - [ ] Run ClangFormat only for manually invoked formatting commands
- Default formatting style
  - [ ] LLVM
  - [ ] Google
  - [ ] Chromium
  - [ ] Mozilla
  - [ ] WebKit
  - [x] Visual Studio

### Indentation

- [ ] Indent braces

```Cpp

class MyClass {
    int Function() {
        return 0;
    }
}

```

- Indent each line relative to
  - [ ] Outermost parenthesis
  - [ ] Innermost parenthesis
  - [x] Beginning of statement

```Cpp
value1 = 1 + OuterFunction(nullptr,
    InnerFunction(true,
    false));

value2 = 2 +
    OuterFunction(nullptr,
    InnerFunction(true, false));

value3 = 3 +
    InnerFunction(true,
    false);
```

- With parentheses, align new lines when i type them
  - [ ] Align contents to opening parenthesis
  - [x] Indent new lines
- [x] In existing code, use the setting for alignment of new lines within parenthesis

```Cpp
void Function(int a,
    int b);
```

- [x] Indent case contents
- [x] Indent case labels
- [ ] Indent braces following a case statement

```Cpp
switch (name) {
    case 1:
    {
        break;
    }
    case 2:
        break;
}
```

- [ ] Indent braces of lambdas

```Cpp
auto square = [](int number) {
    return number * number;
};

for_each(v.begin(), v.end(), [](int &number) {
    number++;
});
```

- Position of goto labels
  - [x] One indent to the left
  - [ ] Move to the leftmost column
  - [ ] Leave indented

```Cpp
class MyClass {
    void Function() {
        goto MyLabel;
    MyLabel:
        return;
    }
}
```

- Position of preprocessor directives
  - [ ] One indent to the left
  - [x] Move to the leftmost column
  - [ ] Leave indented

```Cpp
class MyClass {
    void Function() {
#if DEBUG
        DebugPrint();
#endif
    }
}
```

- [ ] Indent access specifier

```Cpp
class MyClass {
public:
    MyClass();
}
```

- [x] Indent namespace contents

```Cpp
namespace MyNamespace
{
    struct MyStruct {
        int variable;
    };
}
```

- [x] Preserve indentation of comments

```Cpp
#pragma once

         //////////////////
         // Declarations //
         //////////////////

void Function1();
void Function2();
```

### New Lines

- Position of Open Braces
  - Position of open braces for namespaces
    - [ ] Move to a new line
    - [x] Keep on the same line, but add a space before
    - [ ] Don't automatically reposition

```Cpp
namespace Namespace1 {
    namespace Namespace2 {
    }
}
```

  - Position of open braces for types
    - [ ] Move to a new line
    - [x] Keep on the same line, but add a space before
    - [ ] Don't automatically reposition

```Cpp
struct MyStruct {
    int unused;
};

class Mylass1 {
    int unused;
};
```

  - Position of open braces for functions
    - [ ] Move to a new line
    - [x] Keep on the same line, but add a space before
    - [ ] Don't automatically reposition

```Cpp
void Function2() {
}

void Class1::Function1() {
}
```

  - Position of open braces for control blocks
    - [ ] Move to a new line
    - [x] Keep on the same line, but add a space before
    - [ ] Don't automatically reposition

```Cpp
void Function() {
    while (cin >> word) {
        if (word.length() > 2) {
        }
    }
}
```

  - Position of open braces for lambdas
    - [ ] Move to a new line
    - [x] Keep on the same line, but add a space before
    - [ ] Don't automatically reposition

```Cpp
void Function() {
    auto lambda1 = []() {
    };
    auto lambda2 = [&]() {
    };
}
```
  - Position of open braces for scopes
    - [ ] Place braces on separate lines

```Cpp
void Function() {
    // Scope
    { int i;
    }
}
```

- Position of Close Braces
  - [ ] For empty types, move closing braces to the same line as opening brace
  - [ ] For empty function bodies, move closing braces to the same line as opening braces

```Cpp
class MyException {
}

MyClass::~MyClass() {
}
```

- Position of Keywords
  - [ ] Place 'catch' and similar keywords on a new line
  - [ ] Place 'else' on a new line
  - [ ] Place 'while' in a do-while loop on a new line

```Cpp
try {
} catch (...) {
}

if (a < b) {
} else {
}

do {
} while (false);
```

### Spacing

- Spacing for function parentheses
  - Spacing between function names and opening parentheses of argument lists
    - [ ] Insert a space
    - [x] Remove spaces
    - [ ] Don't change spaces
  - [ ] Insert space within parenthesis of an argument list
  - [ ] Insert space between parenthesis when argument list is empty

- Spacing for control blocks
  - [x] Insert space between keyword and opening parenthesis
  - [ ] Insert space within parenthesis of a control statement

- Spacing for lambdas
  - [x] Insert space before opening parenthesis of lambda parameter list

- Spacing for C-style cases
  - [ ] Insert space within parenthesis of a C-style cast
  - [ ] Insert space after closing parenthesis of C-style cast

- Spacing for expressions
  - [ ] Insert space within parenthesis of parenthesized expression

- Spacing for braces
  - [x] Insert space before opening brace of blocks
  - [ ] Insert space between empty braces
  - [x] Insert space before opening brace of uniform initialization and initializer list
  - [x] Insert space within braces of uniform initialization and initializer list
  - [x] Preserve spaces inside uniform initialization and initializer list

- Spacing for brackets
  - [ ] Insert space before opening square brackets 
  - [ ] Insert space within square brackets
  - [ ] Insert space before empty square brackets
  - [ ] Insert space between empty square brackets
  - [x] Group square brackets for multi-dimensional arrays together
  - [ ] Insert space within square brackets for lambdas
  - [ ] Insert space between empty square brackets for lambdas

- Spacing for delimeters
  - [ ] Insert space before commas
  - [x] Insert space after commas
  - [x] Remove spaces before and after member operators
  - [ ] Insert spaces before colon for base in type declarations
  - [ ] Insert spaces before colon for constructors
  - [x] Remove space before semicolons
  - [x] Insert space after semicolons

- Spacing for operators
  - [x] Remove spaces between and after binary operators
  - Binary operators
    - [x] Insert spaces before and after binary operators
    - [ ] Remove spaces around binary operators
    - [ ] Don't change spaces around binary operators
  - Assignment operators
    - [x] Insert spaces around assignment operators
    - [ ] Remove spaces around assignment operators
    - [ ] Don't change spaces around assignment operators
  - Pointer/reference alignment
    - [ ] Align left
    - [ ] Align center
    - [x] Align right
    - [ ] Leave unchanged
  - Conditional operator
    - [x] Insert spaces around conditional operators
    - [ ] Remove spaces around conditional operators
    - [ ] Don't change spaces around conditional operators

```Cpp
// Remove spacing between function names and opening parentheses of argument lists
// No space within parentheses of an argument lists
void Function1(int a) {
    Function2(a);
}

// No space between parentheses when argument list is empty
void Function1()
{
    Function2();
}

// Insert space between keyword and opening parenthesis
// No space within parenthesis of a control statement
void Function(int a, int b) {
    if (a < b) {
    }
}

// Insert space before opening parenthesis of lambda parameter list
void Function() {
    auto square = [] (int a) { return a * a; };
}

// No space within parenthesis of a C-style cast
// No space after closing parenthesis of C-style cast
void Function(int a) {
    double b = (double)a / 2;
}

// No space within parenthesis of parenthesized expression
void Function(int a) {
    int b = (a + 1) / 2;
}

// Insert space before opening brace of blocks
if (i == 0) {
    return 0;
}

// No space between empty braces
void Function() {
    int *i = new int{};
    if (i != nullptr) {}
}

// Insert space within braces of uniform initialization and initializer lists
void Function() {
    vector<int> numbers = { 1, 2, 3 };
}

// Preserve spaces inside uniform initialization and initializer lists
void Function() {
    vector<int> numbers = { 1,  2,  3,
                            10, 20, 30 };
}

// No space before/within square bracket
int Front(const vector<int> &numbers) {
    return numbers[0];
}

// No space before empty square brackets
void Function() {
    int numbers[] = { 1, 2, 3 };
}

// Group square brackets for multi-dimensional arrays together
void Function() {
    int numbers [][3] = { 1, 2, 3 };
    numbers [0][0] = 0;
}

// No space within square brackets for lambdas
void Function(int a) {
    auto empty = [a] { return; };
}

// No space between empty square brackets for lambdas
void Function() {
    auto empty = [] { return; };
}

// No spacing before commas
// Insert spacing after commas
void Function1(int a, int b) {
    Function2(a, b);
}

// Remove spaces before and after member operators
void Function(vector<int> &numbers) {
    numbers.push_back(0);
}

// No space before colon for base in type declarations
class MyClass: public MyBaseClass {
}

// No space before colon for constructors
MyClass::MyClass(): m_variable(0) {
}

// Remove space before semicolons
// Insert space after semicolons
void Function(int a) {
    for (int i = 1; i <= a; i++)
        cout << i << endl;
}

// Remove spaces between and after binary operators
void Function(int a, int b) {
    a++;
    ++b;
}

// Spaces before and after binary operators
void Function(int a, int b) {
    int sum = a + b;
}

// Pointer/reference alignment to the right
void Function(int *pInt, vector<int> &numbers);

// Insert spaces between condition operators
void Function(int a) {
    bool positive = a > 0 ? true : false;
}
```