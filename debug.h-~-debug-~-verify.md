```c++
bool debug::verify(std::istream &ios) noexcept;
```

### Description

Checks and clears I/O state then flushes input stream.

Typical usage of this function is to apply user input validation inside a loop.

### Parameters

- ```ios``` --> reference to an istream object.

### Return value

Returns true if the failbit or badbit of input stream is set else returns false.

### Exceptions

Never throws exception.

### Examples

In the following example, we loop until user input is a valid integer.

```c++
#include <iostream>
#include <JLC/debug.h>

int main(){
    int num;
    do{
        std::cout << "num = ";
        std::cin >> num;
    }while(!debug::verify(std::cin));
    std::cout << num << std::endl;
}
```

```
num = test
num = 42
42
```

### See also

- [namespace debug]

[namespace debug]: https://github.com/Baptistou/JLC/wiki/debug.h-~-namespace-debug
