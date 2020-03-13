```cpp
struct datetime_type;
```

### Description

Defines structure to store date/time representation.

Not all members below need to be initialized in order to be handled by calendar functions.
The helper function [[make_datetime | calendar.h ~ calendar ~ make_datetime]] permits to easily initialize a ```datetime_type``` structure by calculating default values for other members.

### Member variables

| Name                    | Value                   | Description                                                      |
|-------------------------|-------------------------|------------------------------------------------------------------|
| year                    | integer from 1 to 292277025 | Year                                                         |
| month                   | integer from 1 to 12    | Month                                                            |
| yweek                   | integer from 1 to 53    | Week of year (optional)                                          |
| mweek                   | integer from 1 to 5     | Week of month (optional)                                         |
| yday                    | integer from 1 to 366   | Day of year (optional)                                           |
| mday                    | integer from 1 to 31    | Day of month                                                     |
| wday                    | integer from 1 to 7     | Day of week (optional)                                           |
| hour                    | integer from 0 to 23    | Hour                                                             |
| min                     | integer from 0 to 59    | Minute                                                           |
| sec                     | integer from 0 to 59    | Second                                                           |
| milli                   | integer from 0 to 999   | Millisecond                                                      |

### Examples

### See also

- [[calendar.h]]
- [[calendar.h ~ calendar ~ clock_type]]
- [[calendar.h ~ calendar ~ make_datetime]]
- https://en.wikipedia.org/wiki/ISO_8601
