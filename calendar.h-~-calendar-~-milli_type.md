```c++
namespace calendar::milli { typedef /* implementation defined */ milli_type; }
```

### Description

Defines integer type to store the representation of milliseconds in a second.

An [ISO 8601] valid ```milli_type``` must have a value between 0 and 999, in which case it can be safely handled as a ```milli``` parameter such as in [datetime_type][calendar::datetime_type] or [Date] constructor, otherwise the program is ill-formed.

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [operator>> <br> operator<<][operators]          | I/O stream operators for calendar types.                          |

### Examples

In the following example, we display seconds and milliseconds from a date.

```c++
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using namespace calendar::second;
using namespace calendar::milli;

int main(){
    const Date date = Date(12345LL);
    const second_type sec = date.second();
    const milli_type milli = date.milli();
    std::cout << date << std::endl;
    std::cout << sec << "." << milli << std::endl;
}
```

```
0001-01-01T00:00:12.345+0000
12.345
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
