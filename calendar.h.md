```c++
#include <JLC/calendar.h>
```

### Description

Utility for [ISO 8601] date/time, period and interval manipulation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` enables character sequence functions.

### Content

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [calendar]              | Defines the namespace ```calendar``` and provides types, constants, exceptions and utility functions for calendar algorithm. |
| [date]                  | Defines the namespace ```date``` and provides types, constants, exceptions and utility functions for date/time manipulation. |
| [Date]                  | Defines a container class of a date/time representation.                                   |
| [exceptions]            | Provides a set of exceptions used within [Date], [Interval] and [Period] classes.          |
| [interval]              | Defines the namespace ```interval``` and provides types, constants, exceptions and utility functions for interval manipulation. |
| [Interval]              | Defines of a container class of a range of date/time representations.                      |
| [macros]                | Provides a set of constants as preprocessor macros.                                        |
| [period]                | Defines the namespace ```period``` and provides types, constants, exceptions and utility functions for period manipulation. |
| [Period]                | Defines a container class of a duration/period representation.                             |

### See also

- [ISO 8601]

[Date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-Date
[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[Interval]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-Interval
[Period]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-Period
[calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar
[date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date
[exceptions]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-exceptions
[interval]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval
[macros]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-macros
[period]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period
