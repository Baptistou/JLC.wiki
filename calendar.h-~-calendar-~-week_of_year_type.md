```cpp
namespace calendar::week_of_year { typedef /* implementation defined */ week_of_year_type; }
```

### Description

Defines integer type to store the representation of weeks in a year.

An ISO 8601 valid ```week_of_year_type``` must have a value between 1 and 53, in which case it can be safely handled as a ```yweek``` parameter such as in ```datetime_type``` structure, otherwise it is undefined behaviour.

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[operator>> \| calendar.h ~ calendar ~ operators]] <br> [[operator<< \| calendar.h ~ calendar ~ operators]] | I/O stream operators for calendar types. |

### Examples

In the following example, we display today's week of year :
```cpp
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using namespace calendar::week_of_year;

int main(){
    Date today = Date::now();
    week_of_year_type yweek = today.week_of_year();
    std::cout << today << std::endl;
    std::cout << "week of year = " << yweek << std::endl;
}
```
```
2020-03-27T11:29:19
week of year = 13
```

### See also

- [[calendar.h ~ calendar]]
- [[calendar.h ~ calendar ~ datetime_type]]
- [[calendar.h ~ calendar ~ Date]]
- [[debug.h ~ debug ~ verify]]
- https://en.wikipedia.org/wiki/ISO_8601
