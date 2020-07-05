```c++
#define CONSTANT /* implementation defined */
```

### Description

Provides a set of constants as preprocessor macros.

### Clock constants

| Name                    | Value                   | Description                                                      |
|-------------------------|-------------------------|------------------------------------------------------------------|
| CLOCK_MAX               | ```0x7FFFFFFFFFFFFFFFLL``` | The maximum value of [clock_type][calendar::clock_type].      |
| CLOCK_MIN               | ```0x8000000000000001LL``` | The minimum value of [clock_type][calendar::clock_type].      |
| CLOCK_NAN               | ```0x8000000000000000LL``` | The reserved value of [clock_type][calendar::clock_type] for *Not a Number* representation. |
| CLOCK_UNIX_EPOCH        | ```62135596800000LL```  | Time elapsed from [Anno Domini] to [Unix Epoch] = 0001-01-01 => 1970-01-01. |
| CLOCK_GREGORIAN         | ```31556952000LL```     | An average duration of one Gregorian year = 365.2425 days.       |
| CLOCK_YEAR              | ```31536000000LL```     | A duration of one year = 365 days.                               |
| CLOCK_MONTH             | ```2678400000LL```      | A duration of one month = 31 days.                               |
| CLOCK_WEEK              | ```604800000LL```       | A duration of one week = 7 days.                                 |
| CLOCK_DAY               | ```86400000LL```        | A duration of one day = 24 hours.                                |
| CLOCK_HOUR              | ```3600000LL```         | A duration of one hour = 60 minutes.                             |
| CLOCK_MINUTE            | ```60000LL```           | A duration of one minute = 60 seconds.                           |
| CLOCK_SECOND            | ```1000LL```            | A duration of one second = 1000 milliseconds.                    |
| CLOCK_MILLI             | ```1LL```               | A duration of one millisecond.                                   |

### I/O format constants

| Name                    | Value                   | Description                                                      |
|-------------------------|-------------------------|------------------------------------------------------------------|
| PRINT_FORMAT_DATE_ISO   | ```"%04d-%02d-%02d"```  | [ISO 8601] representation of a date for function ```printf()```.   |
| PRINT_FORMAT_TIME_ISO   | ```"T%02d:%02d:%02d"``` | [ISO 8601] representation of a time for function ```printf()```.   |
| PRINT_FORMAT_TIME_ISOEXT | ```"T%02d:%02d:%02d.%03d"``` | [ISO 8601] extended representation of a time for function ```printf()```. |
| PRINT_FORMAT_DATETIME_ISO | ```"%04d-%02d-%02dT%02d:%02d:%02d"``` | [ISO 8601] representation of a date/time for function ```printf()```. |
| PRINT_FORMAT_DATETIME_ISOEXT | ```"%04d-%02d-%02dT%02d:%02d:%02d.%03d"``` | [ISO 8601] extended representation of a date/time for function ```printf()```. |
| SCAN_FORMAT_DATE_ISO    | ```"%9d%n-%2d%n-%2d%n"``` | [ISO 8601] representation of a date for function ```scanf()```.  |
| SCAN_FORMAT_TIME_ISO    | ```"T%2d%n:%2d%n:%2d%n.%3d%n"``` | [ISO 8601] representation of a time for function ```scanf()```. |
| SCAN_FORMAT_DATETIME_ISO | ```"%9d%n-%2d%n-%2d%n%*1[T ]%2d%n:%2d%n:%2d%n.%3d%n"``` | [ISO 8601] representation of a date/time for function ```scanf()```. |

### See also

- [Anno Domini]
- [ISO 8601]
- [Unix Epoch]
- [calendar::clock_type]
- [calendar]

[Anno Domini]: https://en.wikipedia.org/wiki/Anno_Domini
[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[Unix Epoch]: https://en.wikipedia.org/wiki/Unix_time
[calendar::clock_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-clock_type
[calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h
