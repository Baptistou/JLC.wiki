```c++
std::ios& disable(std::ios &ios) noexcept;
```

### Description

Sets debug flag to ```debug::off``` in iostream. Calls the function [debug::flag].

### Parameters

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
    std::cout << debug::disable;
    std::cin >> debug::disable;
}
```

### See also

- [debug::enable]
- [debug::flag]
- [namespace debug]

[debug::enable]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-enable
[debug::flag]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-flag
[namespace debug]: https://github.com/Baptistou/JLC/wiki/debug.h-~-namespace-debug
