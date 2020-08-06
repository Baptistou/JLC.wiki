```c++
struct datetime_type;
```

### Description

Defines structure to store human-readable date/time representation.

Not all members below need to be initialized in order to be handled by calendar functions.
The helper function [calendar::make_datetime] permits to easily initialize a ```datetime_type``` structure by calculating default values for other members.
If one member is initialized with a value outside of its predefined range or if the resulting ```datetime_type``` does not represent a valid [ISO 8601] date, the program is ill-formed and might result in undefined behaviour.

The maximum value for ```datetime_type``` is ```292277025-08-18T07:12:55.807+0000```.

### Member variables

| Name               | Value                        | Description                                                      |
|--------------------|------------------------------|------------------------------------------------------------------|
| year               | integer from 1 to 292277025  | Year                                                             |
| month              | integer from 1 to 12         | Month                                                            |
| yweek              | integer from 1 to 53         | Week of year (optional)                                          |
| mweek              | integer from 1 to 5          | Week of month (optional)                                         |
| yday               | integer from 1 to 366        | Day of year (optional)                                           |
| mday               | integer from 1 to 31         | Day of month                                                     |
| wday               | integer from 1 to 7          | Day of week (optional)                                           |
| hour               | integer from 0 to 23         | Hour                                                             |
| min                | integer from 0 to 59         | Minute                                                           |
| sec                | integer from 0 to 59         | Second                                                           |
| milli              | integer from 0 to 999        | Millisecond                                                      |
| utctz              | integer from -1800 to +1800  | [UTC time zone]                                                  |

### Examples

```c++
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using typename calendar::datetime_type;

int main(){
    constexpr datetime_type datetime = calendar::make_datetime(2012,12,12);
    std::cout << "Day of year = " << datetime.yday << std::endl;
    std::cout << "Week of year = " << datetime.yweek << std::endl;
}
```

```
Day of year = 347
Week of year = 50
```

### See also

- [ISO 8601]
- [UTC time zone]
- [calendar::clock_type]
- [calendar::duration_type]
- [calendar::is_datetime]
- [calendar::make_datetime]
- [namespace calendar]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[UTC time zone]: https://en.wikipedia.org/wiki/Time_zone
[calendar::clock_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-clock_type
[calendar::duration_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-duration_type
[calendar::is_datetime]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-is_datetime
[calendar::make_datetime]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-make_datetime
[namespace calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-calendar
