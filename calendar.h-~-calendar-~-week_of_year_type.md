```c++
namespace calendar::week_of_year { typedef /* implementation defined */ week_of_year_type; }
```

### Description

Defines integer type to store the representation of weeks in a year.

An [ISO 8601] valid ```week_of_year_type``` must have a value between 1 and 53, in which case it can be safely handled as a ```yweek``` parameter such as in [datetime_type][calendar::datetime_type] structure, otherwise the program is ill-formed.

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [operator>> <br> operator<<][operator IO]        | I/O stream operators for calendar types.                          |

### Examples

In the following example, we display today's week of year.

```c++
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using namespace calendar::week_of_year;

int main(){
    const Date today = Date::now();
    const week_of_year_type yweek = today.week_of_year();
    std::cout << today << std::endl;
    std::cout << yweek << std::endl;
}
```

```
2020-03-27T11:29:19+0000
13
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
