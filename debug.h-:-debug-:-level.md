```cpp
template <short flag> std::ios& level(std::ios &ios) noexcept;
```

### Description

Sets debug flag to the specified level in iostream. Calls the function [[debug::flag \| debug.h : debug : flag]].

### Parameters

* ```flag``` --> integer between 0 and 3 corresponding to the level of debug (0 = ```debug::off```, N = ```debug::levelN```).
* ```ios``` --> reference to an iostream object.

### Return value

Returns a reference to ```ios``` passed in argument.

### Exceptions

Never throws exception. If call to [[debug::flag \| debug.h : debug : flag]] fails, the debug flag is unchanged and the iostream state is set to ```std::badbit```.

### Examples

```cpp
#include <iostream>
#include <JLC/debug.h>

int main(){
    std::cout << debug::level<0>;
    std::cin >> debug::level<3>;
}
```

### See also

* [[debug.h : debug]]
* [[debug.h : debug : disable]]
* [[debug.h : debug : enable]]
* [[debug.h : debug : flag]]
