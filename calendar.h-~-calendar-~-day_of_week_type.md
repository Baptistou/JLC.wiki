```c++
namespace calendar::day_of_week { typedef /* implementation defined */ day_of_week_type; }
```

### Description

Defines integer type to store the representation of days in a week.

An [ISO 8601] valid ```day_of_week_type``` must have a value between 1 and 7, in which case it can be safely handled as a ```wday``` parameter such as in [datetime_type][calendar::datetime_type] structure, otherwise the program is ill-formed.

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [operator>> <br> operator<<][operator IO]        | I/O stream operators for calendar types.                          |

### Examples

In the following example, the user inputs the day of the week.

```c++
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
>./test.exe
wday = test
wday = 0
wday = 2
Today is Tuesday

>./test.exe
wday = tuesday
Today is Tuesday
```

### See also

- [ISO 8601]
- [calendar::datetime_type]
- [class Date]
- [debug::verify]
- [namespace calendar]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[calendar::datetime_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-datetime_type
[class Date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-class-Date
[debug::verify]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-verify
[namespace calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-calendar
[operator IO]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-operator-IO
