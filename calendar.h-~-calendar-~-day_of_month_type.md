```cpp
namespace calendar::day_of_month { typedef /* implementation defined */ day_of_month_type; }
```

### Description

Defines integer type to store the representation of days in a month.

An ISO 8601 valid ```day_of_month_type``` must have a value between 1 and 31, in which case it can be safely handled as a ```mday``` parameter such as in ```datetime_type``` structure or ```Date``` constructor, otherwise the program is ill-formed.

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[operator>> \| calendar.h ~ calendar ~ operators]] <br> [[operator<< \| calendar.h ~ calendar ~ operators]] | I/O stream operators for calendar types. |

### Examples

In the following example, we display today's day of month :
```cpp
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using namespace calendar::day_of_month;

int main(){
    const Date today = Date::now();
    const day_of_month_type mday = today.day_of_month();
    std::cout << today << std::endl;
    std::cout << mday << std::endl;
}
```
```
2020-03-27T11:29:19+0000
27
```

### See also

- [[calendar.h ~ calendar]]
- [[calendar.h ~ calendar ~ datetime_type]]
- [[calendar.h ~ calendar ~ Date]]
- https://en.wikipedia.org/wiki/ISO_8601
