```cpp
namespace calendar::month { typedef /* implementation defined */ month_type; }
```

### Description

Defines integer type to store the representation of months in a year.

An ISO 8601 valid ```month_type``` must have a value between 1 and 12, in which case it can be safely handled as a ```month``` parameter such as in ```datetime_type``` or ```Date``` constructor, otherwise the program is ill-formed..

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[operator>> \| calendar.h ~ calendar ~ operators]] <br> [[operator<< \| calendar.h ~ calendar ~ operators]] | I/O stream operators for calendar types. |

### Examples

In the following example, we create a valid date with the month specified by user input :
```cpp
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using namespace calendar::month;

int main(){
    month_type month;
    do{
        std::cout << "month = ";
        std::cin >> month;
    }while(!debug::verify(std::cin));
    std::cout << Date(1,month) << std::endl;
}
```
```
month = test
month = 0
month = 2
0001-02-01T00:00:00+0000

month = february
0001-02-01T00:00:00+0000
```

### See also

- [[calendar.h ~ calendar]]
- [[calendar.h ~ calendar ~ datetime_type]]
- [[calendar.h ~ calendar ~ Date]]
- [[debug.h ~ debug ~ verify]]
- https://en.wikipedia.org/wiki/ISO_8601
