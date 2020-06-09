```cpp
#define KEYWORD /* implementation defined */
```

### Description

Defines a set of C++ keywords as preprocessor macros in order to be compatible with older language versions.

### Implementation

```cpp
//C++11 final & override specifiers
#ifndef __cpp_override_control
#define final
#define override
#endif

//C++11 noexcept specifier
#ifndef __cpp_noexcept
#define noexcept throw()
#endif

//C++11 NULL --> nullptr
#ifdef __cpp_nullptr
#undef NULL
#define NULL nullptr
#endif

//C++14 constant expression specifier
#ifndef __cpp_relaxed_constexpr
#define constexpr
#endif

//C++20 immediate function specifier
#ifndef __cpp_consteval
#define consteval
#endif

//C++20 static initialization specifier
#ifndef __cpp_constinit
#define constinit
#endif
```

### Examples

The following code compiles in C++98.

```cpp
#include <JLC/debug.h>

constexpr int abs(int val) noexcept { return (val<0)? -val : val; }
```

### See also

- [debug]
- https://en.cppreference.com/w/cpp/keyword

[debug]: https://github.com/Baptistou/JLC/wiki/debug.h
