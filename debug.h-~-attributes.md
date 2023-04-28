```c++
#define ATTRIBUTE /* implementation defined */
#define ATTRIBUTE(args...) /* implementation defined */
```

### Description

Defines a set of C++ attributes as preprocessor macros in order to be compatible accross compilers and language versions.

### Generic attributes

| Attribute               | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| DEPRECATED              | Specifies that a name is allowed to be used but discouraged because it might be removed or replaced in future releases. |
| ERROR(message)          | Specifies that a name is not allowed to be used resulting in compilation failure.          |
| EXPERIMENTAL            | Specifies that a name is allowed to be used but might evolve in future updates.            |
| GCCATTR(attrib)         | Adds the specified attribute to a name --> expands to ```__attribute__((attrib))``` or ```[[gnu::attrib]]```. |
| UNUSED                  | Prevents the compiler to emit diagnostic if a name is not used in the program.             |
| WARNING(message)        | Specifies that a name might be incorrectly used and emits the specified message.           |

### Class/struct attributes

| Attribute               | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| TRIVIAL                 | Specifies that a class/struct is defined with non-trivial constructors and destructor does not have any side effects and informs the compiler that variables of this type should be warned about if unused just like variables of fundamental types. |

### Function attributes

| Attribute               | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| FLATTEN                 | Specifies that every call inside a function should be inlined if possible.                 |
| FORMAT(type,fmtid,argsid) | Specifies that a function takes printf, scanf, strftime or strfmon style arguments that should be type-checked against a format string. ```type``` = name of the formatting function, ```fmtid``` = index of format string parameter, ```argsid``` = index of variable parameters or 0 if omitted. |
| NODISCARD               | Informs the compiler to warn about if caller to a function does not use its return value.  |
| NONNULL                 | Specifies that a function which takes at least one argument of pointer type does not accept nor check NULL. |
| NORETURN                | Specifies that a function never returns e.g. exits the program or throws value/exception.  |
| NOTHROW                 | Specifies that a function never throw.                                                     |
| PURE                    | Specifies that a function is pure i.e. does not have any side effects and is candidate to compiler optimizations. |
| RETURNS_NONNULL         | Specifies that a function returning a pointer never returns NULL.                          |

### Statement attributes

| Attribute               | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| FALLTHROUGH             | Specifies that the fall through from the previous case label is intentional and should not be diagnosed by the compiler. |

### Examples

Use of attributes in function definition.

```c++
#include <JLC/debug.h>

NODISCARD NOTHROW PURE
constexpr int abs(int val) noexcept { return (val<0)? -val : val; }
```

### See also

- [debug]
- https://en.cppreference.com/w/cpp/language/attributes
- https://gcc.gnu.org/onlinedocs/gcc/Attribute-Syntax.html

[debug]: https://github.com/Baptistou/JLC/wiki/debug.h
