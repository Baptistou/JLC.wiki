```c++
namespace calendar::day_of_month { typedef /* implementation defined */ day_of_month_type; }
```

### Description

Defines integer type to store the representation of days in a month.

An [ISO 8601] valid ```day_of_month_type``` must have a value between 1 and 31, in which case it can be safely handled as a ```mday``` parameter such as in [datetime_type][calendar::datetime_type] or [class Date] constructor, otherwise the program is ill-formed.

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [operator>> <br> operator<<][operator IO]        | I/O stream operators for calendar types.                          |

### Examples

In the following example, we display today's day of month.

```c++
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

- [ISO 8601]
- [calendar::datetime_type]
- [class Date]
- [namespace calendar]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[calendar::datetime_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-datetime_type
[class Date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-class-Date
[namespace calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-calendar
[operator IO]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-operator-IO
