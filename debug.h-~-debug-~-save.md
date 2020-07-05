```c++
std::ios& save(std::ios &ios) noexcept;
```

### Description

Saves current iostream properties.

[debug::flag], ```ios.exceptions```, ```ios.fill```, ```ios.flags``` and ```ios.precision``` properties are saved, ```ios``` state is unchanged.
Then these properties can be restored by calling the function [debug::reset].
Next call to ```debug::save``` replaces the previously saved properties.
Typical usage of this function is to apply some iostream properties temporarily.

### Parameters

- ```ios``` --> reference to an iostream object.

### Return value

Returns a reference to ```ios``` passed in argument.

### Exceptions

Never throws exception.

### Examples

In the following example, we overload operator<< and apply specific formatting without affecting the rest of our program.

```c++
#include <iostream>
#include <JLC/debug.h>

struct Object {
    int data;
    friend std::ostream& operator<<(std::ostream &out, const Object &obj){
        return out << debug::save << std::hex << std::showbase << std::uppercase << obj.data << debug::reset;
    }
};
```

### See also

- [debug::flag]
- [debug::reset]
- [namespace debug]

[debug::flag]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-flag
[debug::reset]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-reset
[namespace debug]: https://github.com/Baptistou/JLC/wiki/debug.h-~-namespace-debug
