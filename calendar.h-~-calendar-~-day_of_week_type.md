```cpp
namespace calendar::day_of_week { typedef /* implementation defined */ day_of_week_type; }
```

### Description

Defines integer type to store the representation of days in a week.

An ISO 8601 valid ```day_of_week_type``` must have a value between 1 and 7, in which case it can be safely handled as a ```wday``` parameter such as in ```datetime_type``` structure, otherwise the program is ill-formed.

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[operator>> \| calendar.h ~ calendar ~ operators]] <br> [[operator<< \| calendar.h ~ calendar ~ operators]] | I/O stream operators for calendar types. |

### Examples

In the following example, the user input the day of the week.
```cpp
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using namespace calendar::day_of_week;

int main(){
    day_of_week_type wday;
    do{
        std::cout << "wday = ";
        std::cin >> wday;
    }while(!debug::verify(std::cin));
    std::cout << "Today is " << wday << std::endl;
}
```
```
wday = test
wday = 0
wday = 2
Today is Tuesday

wday = tuesday
Today is Tuesday
```

### See also

- [[calendar.h ~ calendar]]
- [[calendar.h ~ calendar ~ datetime_type]]
- [[calendar.h ~ calendar ~ Date]]
- [[debug.h ~ debug ~ verify]]
- https://en.wikipedia.org/wiki/ISO_8601
