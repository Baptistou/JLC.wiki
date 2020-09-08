```c++
class Date { /* declarations */ }
```

### Description

Defines a container class of a date/time representation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` and ```<ctime>``` enables character sequence and local time functions.

### Member functions

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [(constructor)]         | Constructs a new date.                                                                     |
| (destructor)            | Destroys a date.                                                                           |
| [is_null]               | Returns true if date equals [date::null].                                                  |
| [is_leap_year]          | Returns true if date is a Gregorian leap year.                                             |
| [to_clock]              | Returns date's internal clock.                                                             |
| [to_datetime]           | Returns date's internal datetime structure.                                                |
| [ISO]                   | Returns date as [ISO 8601] string representation.                                          |
| [year]                  | Returns date's year.                                                                       |
| [month]                 | Returns date's month.                                                                      |
| [week_of_year]          | Returns date's week of year.                                                               |
| [week_of_month]         | Returns date's week of month.                                                              |
| [day_of_year]           | Returns date's day of year.                                                                |
| [day_of_month]          | Returns date's day of month.                                                               |
| [day_of_week]           | Returns date's day of week.                                                                |
| [hour]                  | Returns date's hour.                                                                       |
| [minute]                | Returns date's minute.                                                                     |
| [second]                | Returns date's second.                                                                     |
| [milli]                 | Returns date's millisecond.                                                                |
| [timezone]              | Returns date's time zone.                                                                  |
| [now]                   | Returns current date.                                                                      |
| [format]                | Returns date as string with the specified format.                                          |
| [parse]                 | Constructs a new date from string with the specified format.                               |
| [swap]                  | Swaps the contents.                                                                        |

### Operators

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [operator bool]         | Returns true if date is not null.                                                          |
| [operator clock_type]   | Returns date's internal clock.                                                             |
| [operator datetime_type] | Returns date's internal datetime structure.                                               |
| [operator=][operator assign] | Assigns a date.                                                                       |
| [operator<=>][operator compare] | Compares two dates.                                                                |
| [operator+ <br> operator- <br> operator* <br> operator+= <br> operator-=][operator arithmetic] | Arithmetics with dates. |
| [operator&][operator timezone] | Sets date's time zone.                                                              |
| [operator>> <br> operator<<][operator IO] | I/O stream operators for dates.                                          |

### See also

- [ISO 8601]
- [calendar]

[(constructor)]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-constructors
[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[ISO]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-ISO
[calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h
[date::null]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-null_type
[day_of_month]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-day_of_month
[day_of_week]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-day_of_week
[day_of_year]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-day_of_year
[format]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-format
[hour]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-hour
[is_leap_year]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-is_leap_year
[is_null]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-is_null
[milli]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-milli
[minute]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-minute
[month]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-month
[now]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-now
[operator IO]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-operator-IO
[operator arithmetic]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-operator-arithmetic
[operator assign]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-operator-assign
[operator bool]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-operator-bool
[operator clock_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-operator-clock_type
[operator compare]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-operator-compare
[operator datetime_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-operator-datetime_type
[operator timezone]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-operator-timezone
[parse]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-parse
[second]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-second
[swap]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-swap
[timezone]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-timezone
[to_clock]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-to_clock
[to_datetime]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-to_datetime
[week_of_month]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-week_of_month
[week_of_year]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-week_of_year
[year]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-year
