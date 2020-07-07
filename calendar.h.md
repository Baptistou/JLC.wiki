```c++
#include <JLC/calendar.h>
```

### Description

Utility for [ISO 8601] date/time, period and interval manipulation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` and ```<ctime>``` enables character sequence and local time functions.

### Content

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [class Date]            | Defines a container class of a date/time representation.                                   |
| [class Interval]        | Defines of a container class of a range of date/time representations.                      |
| [class Period]          | Defines a container class of a duration/period representation.                             |
| [exceptions]            | Provides a set of exceptions used within [class Date], [class Interval] and [class Period]. |
| [macros]                | Provides a set of constants as preprocessor macros.                                        |
| [namespace calendar]    | Defines the namespace ```calendar``` and provides types, constants, exceptions and utility functions for calendar algorithm. |
| [namespace date]        | Defines the namespace ```date``` and provides types, constants, exceptions and utility functions for date/time manipulation. |
| [namespace interval]    | Defines the namespace ```interval``` and provides types, constants, exceptions and utility functions for interval manipulation. |
| [namespace period]      | Defines the namespace ```period``` and provides types, constants, exceptions and utility functions for period manipulation. |

### See also

- [ISO 8601]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[class Date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-class-Date
[class Interval]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-class-Interval
[class Period]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-class-Period
[exceptions]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-exceptions
[macros]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-macros
[namespace calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-calendar
[namespace date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-date
[namespace interval]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-interval
[namespace period]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-period
