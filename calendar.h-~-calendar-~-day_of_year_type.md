```c++
namespace calendar::day_of_year { typedef /* implementation defined */ day_of_year_type; }
```

### Description

Defines integer type to store the representation of days in a year.

An [ISO 8601] valid ```day_of_year_type``` must have a value between 1 and 366, in which case it can be safely handled as a ```yday``` parameter such as in [datetime_type][calendar::datetime_type] structure, otherwise the program is ill-formed.

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [operator>> <br> operator<<][operator IO]        | I/O stream operators for calendar types.                          |

### Examples

In the following example, we display today's day of year.

```c++
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using namespace calendar::day_of_year;

int main(){
    const Date today = Date::now();
    const day_of_year_type yday = today.day_of_year();
    std::cout << today << std::endl;
    std::cout << yday << std::endl;
}
```

```
2020-03-27T11:29:19+0000
87
```

### See also

- [ISO 8601]
- [calendar::datetime_type]
- [class Date]
- [namespace calendar]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[calendar::datetime_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-datetime_type
[class Date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-class-Date
[namespace calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-calendar
[operator IO]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-operator-IO
