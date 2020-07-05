```c++
namespace date::constants { typedef Date const constant_type; }
```

### Description

Defines typename ```constant_type``` and [class Date] constants.

### Constants

The following constants are accessible through namespaces ```date``` and ```date::constants```.

| Name     | Value                                  | Description                                                      |
|----------|----------------------------------------|------------------------------------------------------------------|
| year     | ```0002-01-01T00:00:00+0000```         | A duration of one year = 12 months = 365 or 366 days.            |
| month    | ```0001-02-01T00:00:00+0000```         | A duration of one month = 28 to 31 days.                         |
| week     | ```0001-01-08T00:00:00+0000```         | A duration of one week = 7 days.                                 |
| day      | ```0001-01-02T00:00:00+0000```         | A duration of one day = 24 hours.                                |
| hour     | ```0001-01-01T01:00:00+0000```         | A duration of one hour = 60 minutes.                             |
| minute   | ```0001-01-01T00:01:00+0000```         | A duration of one minute = 60 seconds.                           |
| second   | ```0001-01-01T00:00:01+0000```         | A duration of one second = 1000 milliseconds.                    |
| milli    | ```0001-01-01T00:00:00.001+0000```     | A duration of one millisecond.                                   |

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

- [class Date]
- [interval::constant_type]
- [namespace Period]
- [namespace date]
- [period::constant_type]

[class Date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-class-Date
[interval::constant_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-constant_type
[namespace Period]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period
[namespace date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-date
[period::constant_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-constant_type
