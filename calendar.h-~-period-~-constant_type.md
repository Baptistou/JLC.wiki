```c++
namespace period::constants { typedef Period const constant_type; }
```

### Description

Defines typename ```constant_type``` and [class Period] constants.

### Constants

The following constants are accessible through namespaces ```period``` and ```period::constants```.

| Name               | Value              | Description                                                                |
|--------------------|--------------------|----------------------------------------------------------------------------|
| year               | ```P1Y```          | A duration of one year = 365 days.                                         |
| month              | ```P1M```          | A duration of one month = 31 days.                                         |
| week               | ```P1W```          | A duration of one week = 7 days.                                           |
| day                | ```P1D```          | A duration of one day = 24 hours.                                          |
| hour               | ```PT1H```         | A duration of one hour = 60 minutes.                                       |
| minute             | ```PT1M```         | A duration of one minute = 60 seconds.                                     |
| second             | ```PT1S```         | A duration of one second = 1000 milliseconds.                              |
| milli              | ```PT0.001S```     | A duration of one millisecond.                                             |

### Examples

[date][namespace date] constants take into consideration Gregorian calendar constraints in arithmetics whereas [period][namespace period] constants have fixed duration.

```c++
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;

int main(){
    //February 2000 contains 29 days
    constexpr Date date1 = Date(2000,2,1) + date::month;
    constexpr Date date2 = Date(2000,2,1) + period::month;
    std::cout << date1 << std::endl;
    std::cout << date2 << std::endl;
}
```

```
2000-03-01T00:00:00+0000
2000-03-03T00:00:00+0000
```

### See also

- [class Period]
- [date::constant_type]
- [interval::constant_type]
- [namespace date]
- [namespace period]

[class Period]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-class-Period
[date::constant_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-constant_type
[interval::constant_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-constant_type
[namespace date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-date
[namespace period]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-period
