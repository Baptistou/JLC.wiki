```cpp
std::ios& disable(std::ios &ios) noexcept;
```

### Description

Sets debug flag to ```debug::off``` in iostream. Calls the function [[debug::flag \| debug.h : debug : flag]].

### Parameters

- ```ios``` --> reference to an iostream object.

### Return value

Returns a reference to ```ios``` passed in argument.

### Exceptions

Never throws exception. If call to [[debug::flag \| debug.h : debug : flag]] fails, the debug flag is unchanged and the iostream state is set to ```std::badbit```.

### Examples

```cpp
#include <iostream>
#include <JLC/debug.h>

int main(){
    std::cout << debug::disable;
    std::cin >> debug::disable;
}
```

### See also

* [[debug.h : debug]]
* [[debug.h : debug : enable]]
* [[debug.h : debug : flag]]
