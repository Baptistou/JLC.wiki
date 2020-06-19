```c++
namespace calendar::hour { typedef /* implementation defined */ hour_type; }
```

### Description

Defines integer type to store the representation of hours in a day.

An [ISO 8601] valid ```hour_type``` must have a value between 0 and 23, in which case it can be safely handled as a ```hour``` parameter such as in [datetime_type][calendar::datetime_type] or [Date] constructor, otherwise the program is ill-formed.

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [operator>> <br> operator<<][operators]          | I/O stream operators for calendar types.                          |

### Examples

In the following example, we display today's time.

```c++
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using namespace calendar::hour;
using namespace calendar::minute;

int main(){
    const Date today = Date::now();
    const hour_type hour = today.hour();
    const minute_type min = today.minute();
    std::cout << today << std::endl;
    std::cout << hour << "h" << min << std::endl;
}
```

```
2020-03-27T11:29:19+0000
11h29
```

### See also

- [Date]
- [ISO 8601]
- [calendar namespace]
- [calendar::datetime_type]

[Date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-Date
[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[calendar namespace]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar
[calendar::datetime_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-datetime_type
[operators]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-operators
