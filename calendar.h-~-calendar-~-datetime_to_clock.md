```c++
constexpr clock_type datetime_to_clock(const datetime_type &datetime) noexcept;
constexpr clock_type datetime_to_clock(int year, int month=1, int day=1, int hour=0, int min=0, int sec=0, int milli=0, int utctz=0) noexcept;
```

### Description

Converts [datetime_type][calendar::datetime_type] to [clock_type][calendar::clock_type].

### Parameters

(Mandatory)
- ```datetime```
- ```year```

(Optional)
- ```month```
- ```day```
- ```hour```
- ```min```
- ```sec```
- ```milli```
- ```utctz```

### Return value

If the specified date/time is valid [ISO 8601], then returns a non negative [clock_type][calendar::clock_type], else returns ```CLOCK_NAN```.

### Exceptions

Never throws exception.

### See also

- [ISO 8601]
- [calendar::clock_to_datetime]
- [calendar::clock_type]
- [calendar::datetime_type]
- [namespace calendar]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[calendar::clock_to_datetime]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-clock_to_datetime
[calendar::clock_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-clock_type
[calendar::datetime_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-datetime_type
[namespace calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-calendar
