```cpp
typedef /* implementation defined */ clock_type;
```

### Description

Defines integer type to store duration representation.

```clock_type``` has a size of at least 64 bits and represents milliseconds within a range from ```CLOCK_MIN``` to ```CLOCK_MAX```.

### Examples

Displays total ellapsed milliseconds since *Anno Domini* (```0001-01-01```).
```cpp
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using typename calendar::clock_type;

int main(){
    const Date today = Date::now();
    const clock_type clock = today.to_clock();
    std::cout << today << std::endl;
    std::cout << clock << std::endl;
}
```
```
2020-03-13T09:08:17+0000
63719687297000
```

### See also

- [[calendar.h ~ calendar]]
- [[calendar.h ~ macros]]
- [[calendar.h ~ calendar ~ datetime_type]]
