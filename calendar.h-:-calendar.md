```cpp
namespace calendar { /* ... */ }
```

### Description

Defines the namespace ```calendar``` and provides types, constants, exceptions and utility functions for calendar algorithm.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` enables character sequence functions.

### Member types

| Name               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[clock_type \| calendar.h : calendar : clock_type]] | Defines integer type to store duration representation.        |
| [[datetime_type \| calendar.h : calendar : datetime_type]] | Defines structure to store date/time representation.    |
| [[year_type \| calendar.h : calendar : year_type]] | Defines integer type to store the representation of gregorian years. |
| [[month_type \| calendar.h : calendar : month_type]] | Defines integer type to store the representation of months in a year. |
| [[week_of_year_type \| calendar.h : calendar : week_of_year_type]] | Defines integer type to store the representation of weeks in a year. |
| [[week_of_month_type \| calendar.h : calendar : week_of_month_type]] | Defines integer type to store the representation of weeks in a month. |
| [[day_of_year_type \| calendar.h : calendar : day_of_year_type]] | Defines integer type to store the representation of days in a year. |
| [[day_of_month_type \| calendar.h : calendar : day_of_month_type]] | Defines integer type to store the representation of days in a month. |
| [[day_of_week_type \| calendar.h : calendar : day_of_week_type]] | Defines integer type to store the representation of days of week. |
| [[hour_type \| calendar.h : calendar : hour_type]] | Defines integer type to store the representation of hours in a day. |
| [[minute_type \| calendar.h : calendar : minute_type]] | Defines integer type to store the representation of minutes in an hour. |
| [[second_type \| calendar.h : calendar : second_type]] | Defines integer type to store the representation of seconds in a minute. |
| [[milli_type \| calendar.h : calendar : milli_type]] | Defines integer type to store the representation of milliseconds in a second. |

### Member functions

| Name               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[clock_to_datetime \| calendar.h : calendar: clock_to_datetime]] | Converts ```clock_type``` to ```datetime_type```. |
| [[compare \| calendar.h : calendar: compare]] | |
| [[datetime_to_clock \| calendar.h : calendar: datetime_to_clock]] | Converts a date/time representation to ```clock_type```. |
| [[divide \| calendar.h : calendar: divide]] | |
| [[equals \| calendar.h : calendar: equals]] | |
| [[is_date \| calendar.h : calendar: is_date]] | |
| [[is_datetime \| calendar.h : calendar: is_datetime]] | |
| [[is_leap_year \| calendar.h : calendar: is_leap_year]] | Returns true if the specified year is a leap year.         |
| [[is_nan \| calendar.h : calendar: is_nan]] | |
| [[is_time \| calendar.h : calendar: is_time]] | |
| [[make_datetime \| calendar.h : calendar: make_datetime]] | Creates a valid ```datetime_type```.                     |
| [[minus \| calendar.h : calendar: minus]] | |
| [[modulo \| calendar.h : calendar: modulo]] | |
| [[multiply \| calendar.h : calendar: multiply]] | |
| [[period_to_clock \| calendar.h : calendar: period_to_clock]] | Converts a period representation to ```clock_type```. |
| [[plus \| calendar.h : calendar: plus]] | |

### See also

* [[calendar.h]]
* https://en.wikipedia.org/wiki/ISO_8601
