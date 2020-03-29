```cpp
namespace calendar { /* declarations */ }
```

### Description

Defines the namespace ```calendar``` and provides types, constants, exceptions and utility functions for calendar algorithm.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` enables character sequence functions.

### Member types

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[clock_type \| calendar.h ~ calendar ~ clock_type]] | Defines integer type to store duration representation.        |
| [[datetime_type \| calendar.h ~ calendar ~ datetime_type]] | Defines structure to store date/time representation.    |
| [[year_type \| calendar.h ~ calendar ~ year_type]] | Defines integer type to store the representation of Gregorian years. |
| [[month_type \| calendar.h ~ calendar ~ month_type]] | Defines integer type to store the representation of months in a year. |
| [[week_of_year_type \| calendar.h ~ calendar ~ week_of_year_type]] | Defines integer type to store the representation of weeks in a year. |
| [[week_of_month_type \| calendar.h ~ calendar ~ week_of_month_type]] | Defines integer type to store the representation of weeks in a month. |
| [[day_of_year_type \| calendar.h ~ calendar ~ day_of_year_type]] | Defines integer type to store the representation of days in a year. |
| [[day_of_month_type \| calendar.h ~ calendar ~ day_of_month_type]] | Defines integer type to store the representation of days in a month. |
| [[day_of_week_type \| calendar.h ~ calendar ~ day_of_week_type]] | Defines integer type to store the representation of days of week. |
| [[hour_type \| calendar.h ~ calendar ~ hour_type]] | Defines integer type to store the representation of hours in a day. |
| [[minute_type \| calendar.h ~ calendar ~ minute_type]] | Defines integer type to store the representation of minutes in an hour. |
| [[second_type \| calendar.h ~ calendar ~ second_type]] | Defines integer type to store the representation of seconds in a minute. |
| [[milli_type \| calendar.h ~ calendar ~ milli_type]] | Defines integer type to store the representation of milliseconds in a second. |
| [[timezone_type \| calendar.h ~ calendar ~ timezone_type]] | Defines integer type to store UTC time zone information. |

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[clock_to_datetime \| calendar.h ~ calendar ~ clock_to_datetime]] | Converts ```clock_type``` to ```datetime_type```. |
| [[compare \| calendar.h ~ calendar ~ compare]]   | Compares two ```datetime_type```.                                 |
| [[datetime_to_clock \| calendar.h ~ calendar ~ datetime_to_clock]] | Converts a date/time representation to ```clock_type```. |
| [[divide \| calendar.h ~ calendar ~ divide]]     | Division operation on ```clock_type```.                           |
| [[equals \| calendar.h ~ calendar ~ equals]]     | Returns true if two ```datetime_type``` are equal.                |
| [[is_date \| calendar.h ~ calendar ~ is_date]]   | Returns true if the specified date representation is valid ISO 8601. |
| [[is_datetime \| calendar.h ~ calendar ~ is_datetime]] | Returns true if the specified date/time representation is valid ISO 8601. |
| [[is_leap_year \| calendar.h ~ calendar ~ is_leap_year]] | Returns true if the specified year is a Gregorian leap year. |
| [[is_nan \| calendar.h ~ calendar ~ is_nan]]     | Returns true if the specified ```clock_type``` equals ```CLOCK_NAN```. |
| [[is_time \| calendar.h ~ calendar ~ is_time]]   | Returns true if the specified time representation is valid ISO 8601. |
| [[is_timezone \| calendar.h ~ calendar ~ is_timezone]] | Returns true if the specified UTC time zone information is valid ISO 8601. |
| [[make_datetime \| calendar.h ~ calendar ~ make_datetime]] | Creates a valid ISO 8601 ```datetime_type```.           |
| [[make_timezone \| calendar.h ~ calendar ~ make_timezone]] | Creates a valid ISO 8601 ```timezone_type```.           |
| [[minus \| calendar.h ~ calendar ~ minus]]       | Subtract operation on ```clock_type``` and ```datetime_type```.   |
| [[modulo \| calendar.h ~ calendar ~ modulo]]     | Modulo operation on ```clock_type```.                             |
| [[multiply \| calendar.h ~ calendar ~ multiply]] | Multiply operation on ```clock_type``` and ```datetime_type```.   |
| [[operator>> \| calendar.h ~ calendar ~ operators]] <br> [[operator<< \| calendar.h ~ calendar ~ operators]] | I/O stream operators for calendar types. |
| [[period_to_clock \| calendar.h ~ calendar ~ period_to_clock]] | Converts a period representation to ```clock_type```. |
| [[plus \| calendar.h ~ calendar ~ plus]]         | Sum operation on ```clock_type``` and ```datetime_type```.        |
| [[timezone_to_clock \| calendar.h ~ calendar ~ timezone_to_clock]] | Converts a UTC time zone information to ```clock_type```. |

### Member namespaces

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[constants \| calendar.h ~ calendar ~ constants]] | Contains all calendar constants.                                |
| [[typenames \| calendar.h ~ calendar ~ typenames]] | Contains all calendar typenames.                                |
| [[year \| calendar.h ~ calendar ~ year_type]]    | Contains ```year_type```.                                         |
| [[month \| calendar.h ~ calendar ~ month_type]]  | Contains ```month_type```.                                        |
| [[week_of_year \| calendar.h ~ calendar ~ week_of_year_type]] | Contains ```week_of_year_type```.                    |
| [[week_of_month \| calendar.h ~ calendar ~ week_of_month_type]] | Contains ```week_of_month_type```.                 |
| [[day_of_year \| calendar.h ~ calendar ~ day_of_year_type]] | Contains ```day_of_year_type```.                       |
| [[day_of_month \| calendar.h ~ calendar ~ day_of_month_type]] | Contains ```day_of_month_type```.                    |
| [[day_of_week \| calendar.h ~ calendar ~ day_of_week_type]] | Contains ```day_of_week_type```.                       |
| [[hour \| calendar.h ~ calendar ~ hour_type]]    | Contains ```hour_type```.                                         |
| [[minute \| calendar.h ~ calendar ~ minute_type]] | Contains ```minute_type```.                                      |
| [[second \| calendar.h ~ calendar ~ second_type]] | Contains ```second_type```.                                      |
| [[milli \| calendar.h ~ calendar ~ milli_type]]  | Contains ```milli_type```.                                        |
| [[timezone \| calendar.h ~ calendar ~ timezone_type]]  | Contains ```timezone_type```.                               |

### See also

- [[calendar.h]]
- https://en.wikipedia.org/wiki/ISO_8601
