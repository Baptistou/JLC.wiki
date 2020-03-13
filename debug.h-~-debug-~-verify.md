```cpp
bool debug::verify(std::istream &ios) noexcept;
```

### Description

Checks I/O state flag and flushes input if needed.

Typical usage of this function is to apply user input validation inside a loop.

### Parameters

- ```ios``` --> reference to an istream object.

### Return value

Returns the state of input stream.

### Exceptions

Never throws exception.

### Examples

In the following example, we loop until user input a valid integer :
```cpp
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

- [[debug.h ~ debug]]
