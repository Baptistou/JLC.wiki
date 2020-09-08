```c++
class Period { /* declarations */ }
```

### Description

Defines a container class of a duration/period representation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` and ```<ctime>``` enables character sequence and local time functions.

### Member functions

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [(constructor)]         | Constructs a new period.                                                                   |
| (destructor)            | Destroys a period.                                                                         |
| [is_null]               | Returns true if period equals [period::null].                                              |
| [is_negative]           | Returns true if period is negative.                                                        |
| [is_positive]           | Returns true if period is positive.                                                        |
| [to_clock]              | Returns period's internal clock.                                                           |
| [to_duration]           | Returns period's internal duration structure.                                              |
| [ISO]                   | Returns period as [ISO 8601] string representation.                                        |
| [year]                  | Returns period's year.                                                                     |
| [years]                 | Returns the total period in years.                                                         |
| [month]                 | Returns period's month.                                                                    |
| [months]                | Returns the total period in months.                                                        |
| [week]                  | Returns period's week.                                                                     |
| [weeks]                 | Returns the total period in weeks.                                                         |
| [day]                   | Returns period's day.                                                                      |
| [days]                  | Returns the total period in days.                                                          |
| [hour]                  | Returns period's hour.                                                                     |
| [hours]                 | Returns the total period in hours.                                                         |
| [minute]                | Returns period's minute.                                                                   |
| [minutes]               | Returns the total period in minutes.                                                       |
| [second]                | Returns period's second.                                                                   |
| [seconds]               | Returns the total period in seconds.                                                       |
| [milli]                 | Returns period's millisecond.                                                              |
| [millis]                | Returns the total period in milliseconds.                                                  |
| [now]                   | Returns current processor time elapsed since program execution start.                      |
| [format]                | Returns period as string with the specified format.                                        |
| [parse]                 | Constructs a new period from string with the specified format.                             |
| [swap]                  | Swaps the contents.                                                                        |

### Operators

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [operator bool]         | Returns true if period is not null.                                                        |
| [operator clock_type]   | Returns period's internal clock.                                                           |
| [operator duration_type] | Returns period's internal duration structure.                                             |
| [operator=][operator assign] | Assigns a period.                                                                     |
| [operator<=>][operator compare] | Compares two periods.                                                              |
| [operator+ <br> operator- <br> operator* <br> operator/ <br> operator% <br> operator+= <br> operator-=][operator arithmetic] | Arithmetics with periods. |
| [operator>> <br> operator<<][operator IO] | I/O stream operators for periods.                                        |

### See also

- [ISO 8601]
- [calendar]

[(constructor)]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-constructors
[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[ISO]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-ISO
[calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h
[day]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-day
[days]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-days
[format]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-format
[hour]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-hour
[hours]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-hours
[is_negative]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-is_negative
[is_null]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-is_null
[is_positive]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-is_positive
[milli]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-milli
[millis]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-millis
[minute]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-minute
[minutes]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-minutes
[month]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-month
[months]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-months
[now]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-now
[operator IO]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-operator-IO
[operator arithmetic]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-operator-arithmetic
[operator assign]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-operator-assign
[operator bool]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-operator-bool
[operator clock_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-operator-clock_type
[operator compare]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-operator-compare
[operator duration_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-operator-duration_type
[parse]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-parse
[period::null]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-null_type
[second]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-second
[seconds]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-seconds
[swap]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-swap
[to_clock]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-to_clock
[to_duration]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-to_duration
[week]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-week
[weeks]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-weeks
[year]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-year
[years]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-years
