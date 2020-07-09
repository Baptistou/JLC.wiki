```c++
namespace calendar::month { typedef /* implementation defined */ month_type; }
```

### Description

Defines integer type to store the representation of months in a year.

An [ISO 8601] valid ```month_type``` must have a value between 1 and 12, in which case it can be safely handled as a ```month``` parameter such as in [datetime_type][calendar::datetime_type] or [class Date] constructor, otherwise the program is ill-formed.

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [operator>> <br> operator<<][operator IO]        | I/O stream operators for calendar types.                          |

### Examples

In the following example, we create a valid date with the month specified by user input.

```c++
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
>./test.exe
month = test
month = 0
month = 2
0001-02-01T00:00:00+0000

>./test.exe
month = february
0001-02-01T00:00:00+0000
```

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
