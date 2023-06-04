```c++
std::ios& enable(std::ios &ios) noexcept;
```

### Description

If debug flag equals ```debug::off```, then sets debug flag to ```debug::on``` in iostream, otherwise debug flag is left unchanged. Calls the function [debug::flag].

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
    std::cout << debug::enable;
    std::cin >> debug::enable;
}
```

### See also

- [debug::disable]
- [debug::flag]
- [namespace debug]

[debug::disable]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-disable
[debug::flag]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-flag
[namespace debug]: https://github.com/Baptistou/JLC/wiki/debug.h-~-namespace-debug
