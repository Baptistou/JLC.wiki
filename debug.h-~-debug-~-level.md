```c++
template <short flag> std::ios& level(std::ios &ios) noexcept;
```

### Description

Sets debug flag to the specified level in iostream. Calls the function [debug::flag].

### Parameters

- ```flag``` --> integer between 0 and 3 corresponding to the level of debug (0 = ```debug::off```, N = ```debug::levelN```).
- ```ios``` --> reference to an iostream object.

### Return value

Returns a reference to ```ios``` passed in argument.

### Exceptions

Never throws exception. If call to [debug::flag] fails, the debug flag is unchanged and the iostream state is set to ```std::badbit```.

### Examples

```c++
#include <iostream>
#include <JLC/debug.h>

int main(){
    std::cout << debug::level<0>;
    std::cin >> debug::level<3>;
}
```

### See also

- [debug::disable]
- [debug::enable]
- [debug::flag]
- [namespace debug]

[debug::disable]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-disable
[debug::enable]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-enable
[debug::flag]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-flag
[namespace debug]: https://github.com/Baptistou/JLC/wiki/debug.h-~-namespace-debug
