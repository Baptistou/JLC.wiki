```cpp
typedef /* implementation defined */ clock_type;
```

### Description

Defines integer type to store raw time information.

```clock_type``` has a size of at least 64 bits and represents milliseconds within a range from ```CLOCK_MIN``` to ```CLOCK_MAX```.
It is used internally by :
- [Date] --> it stores the time ellapsed since [Anno Domini].
- [Interval] --> it stores the duration between two dates.
- [Period] --> it provides human-readable API for ```clock_type```.

### Examples

Displays total ellapsed milliseconds since [Anno Domini] and since [Unix Epoch].

```cpp
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using typename calendar::clock_type;

int main(){
    const Date today = Date::now();
    const clock_type clock = today.to_clock();
    std::cout << today << std::endl;
    std::cout << "A.D. Time = " << clock << std::endl;
    std::cout << "Unix Time = " << (clock-CLOCK_UNIX_EPOCH) << std::endl;
}
```

```
2020-03-13T09:08:17+0000
A.D. Time = 63719687297000
Unix Time = 1584090497000
```

### See also

- [Anno Domini]
- [Date]
- [Interval]
- [Period]
- [Unix Epoch]
- [calendar macros]
- [calendar namespace]
- [calendar::datetime_type]
- [calendar::duration_type]

[Anno Domini]: https://en.wikipedia.org/wiki/Anno_Domini
[Date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-Date
[Interval]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-Interval
[Period]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-Period
[Unix Epoch]: https://en.wikipedia.org/wiki/Unix_time
[calendar macros]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-macros
[calendar namespace]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar
[calendar::datetime_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-datetime_type
[calendar::duration_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-duration_type
