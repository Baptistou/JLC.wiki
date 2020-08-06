```c++
namespace calendar { /* declarations */ }
```

### Description

Defines the namespace ```calendar``` and provides types, constants, exceptions and utility functions for calendar algorithm.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` and ```<ctime>``` enables character sequence and local time functions.

### Member types

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [clock_type]            | Defines integer type to store raw time information.                                        |
| [datetime_type]         | Defines structure to store human-readable date/time representation.                        |
| [duration_type]         | Defines structure to store human-readable duration representation.                         |
| [year_type]             | Defines integer type to store the representation of Gregorian years.                       |
| [month_type]            | Defines integer type to store the representation of months in a year.                      |
| [week_of_year_type]     | Defines integer type to store the representation of weeks in a year.                       |
| [week_of_month_type]    | Defines integer type to store the representation of weeks in a month.                      |
| [day_of_year_type]      | Defines integer type to store the representation of days in a year.                        |
| [day_of_month_type]     | Defines integer type to store the representation of days in a month.                       |
| [day_of_week_type]      | Defines integer type to store the representation of days of week.                          |
| [hour_type]             | Defines integer type to store the representation of hours in a day.                        |
| [minute_type]           | Defines integer type to store the representation of minutes in an hour.                    |
| [second_type]           | Defines integer type to store the representation of seconds in a minute.                   |
| [milli_type]            | Defines integer type to store the representation of milliseconds in a second.              |
| [timezone_type]         | Defines integer type to store [UTC time zone] offset.                                      |

### Member functions

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [clock_to_datetime]     | Converts [clock_type] to [datetime_type].                                                  |
| [clock_to_duration]     | Converts [clock_type] to [duration_type].                                                  |
| [compare]               | Compares two [datetime_type] or [duration_type].                                           |
| [datetime_to_clock]     | Converts a [datetime_type] to [clock_type].                                                |
| [duration_to_clock]     | Converts a [duration_type] to [clock_type].                                                |
| [divide]                | Division operation on [clock_type].                                                        |
| [equals]                | Returns true if two [datetime_type] or [duration_type] are equal.                          |
| [is_date]               | Returns true if the specified date representation is valid [ISO 8601].                     |
| [is_datetime]           | Returns true if the specified date/time representation is valid [ISO 8601].                |
| [is_leap_year]          | Returns true if the specified year is a Gregorian leap year.                               |
| [is_nan]                | Returns true if the specified [clock_type] equals ```CLOCK_NAN```.                         |
| [is_time]               | Returns true if the specified time representation is valid [ISO 8601].                     |
| [is_timezone]           | Returns true if the specified [UTC time zone] offset is valid [ISO 8601].                  |
| [make_datetime]         | Initializes a valid [ISO 8601] [datetime_type] structure.                                  |
| [make_duration]         | Initializes a [duration_type] structure.                                                   |
| [minus]                 | Subtract operation on [clock_type] and [datetime_type].                                    |
| [modulo]                | Modulo operation on [clock_type].                                                          |
| [multiply]              | Multiply operation on [clock_type] and [datetime_type].                                    |
| [operator>> <br> operator<<][operator IO] | I/O stream operators for calendar types.                                 |
| [period_to_clock]       | Converts a period representation to [clock_type].                                          |
| [plus]                  | Sum operation on [clock_type] and [datetime_type].                                         |
| [timezone_to_clock]     | Converts a [timezone_type] to [clock_type].                                                |

### Member namespaces

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [constants]             | Contains all calendar constants.                                                           |
| [typenames]             | Contains all calendar typenames.                                                           |
| [year]                  | Contains [year_type].                                                                      |
| [month]                 | Contains [month_type].                                                                     |
| [week_of_year]          | Contains [week_of_year_type].                                                              |
| [week_of_month]         | Contains [week_of_month_type].                                                             |
| [day_of_year]           | Contains [day_of_year_type].                                                               |
| [day_of_month]          | Contains [day_of_month_type].                                                              |
| [day_of_week]           | Contains [day_of_week_type].                                                               |
| [hour]                  | Contains [hour_type].                                                                      |
| [minute]                | Contains [minute_type].                                                                    |
| [second]                | Contains [second_type].                                                                    |
| [milli]                 | Contains [milli_type].                                                                     |
| [timezone]              | Contains [timezone_type].                                                                  |

### See also

- [ISO 8601]
- [UTC time zone]
- [calendar]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[UTC time zone]: https://en.wikipedia.org/wiki/Time_zone
[calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h
[clock_to_datetime]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-clock_to_datetime
[clock_to_duration]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-clock_to_duration
[clock_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-clock_type
[compare]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-compare
[constants]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-constants
[datetime_to_clock]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-datetime_to_clock
[datetime_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-datetime_type
[day_of_month]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-day_of_month_type
[day_of_month_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-day_of_month_type
[day_of_week]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-day_of_week_type
[day_of_week_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-day_of_week_type
[day_of_year]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-day_of_year_type
[day_of_year_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-day_of_year_type
[divide]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-divide
[duration_to_clock]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-duration_to_clock
[duration_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-duration_type
[equals]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-equals
[hour]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-hour_type
[hour_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-hour_type
[is_date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-is_date
[is_datetime]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-is_datetime
[is_leap_year]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-is_leap_year
[is_nan]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-is_nan
[is_time]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-is_time
[is_timezone]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-is_timezone
[make_datetime]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-make_datetime
[make_duration]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-make_duration
[milli]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-milli_type
[milli_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-milli_type
[minus]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-minus
[minute]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-minute_type
[minute_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-minute_type
[modulo]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-modulo
[month]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-month_type
[month_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-month_type
[multiply]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-multiply
[operator IO]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-operator-IO
[period_to_clock]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-period_to_clock
[plus]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-plus
[second]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-second_type
[second_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-second_type
[timezone]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-timezone_type
[timezone_to_clock]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-timezone_to_clock
[timezone_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-timezone_type
[typenames]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-typenames
[week_of_month]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-week_of_month_type
[week_of_month_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-week_of_month_type
[week_of_year]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-week_of_year_type
[week_of_year_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-week_of_year_type
[year]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-year_type
[year_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-year_type
