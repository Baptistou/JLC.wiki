```c++
std::ios& except_on_fail(std::ios &ios) noexcept;
```

### Description

Enables iostream exceptions on ```std::badbit``` and ```std::failbit```.
If manipulation of ```ios``` fails and changes its state, it will throw ```std::ios_base::failure```.
By default, iostream exceptions are disabled.

### Parameters

- ```ios``` --> reference to an iostream object.

### Return value

Returns a reference to ```ios``` passed in argument.

### Exceptions

Never throws exception.

### Examples

An example of use is to throw exception when user input does not match the required type.

```c++
#include <iostream>
#include <JLC/debug.h>

int main(){
    int num;
    std::cout << "number = ";
    std::cin >> debug::except_on_fail >> num;
    std::cout << num << std::endl;
}
```

```
>./test.exe
number = 42
42

>./test.exe
number = test
terminate called after throwing an instance of 'std::__ios_failure'
  what():  basic_ios::clear: iostream error
```

### See also

- [debug::flag]
- [debug::noexcept_on_fail]
- [namespace debug]

[debug::flag]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-flag
[debug::noexcept_on_fail]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-noexcept_on_fail
[namespace debug]: https://github.com/Baptistou/JLC/wiki/debug.h-~-namespace-debug
