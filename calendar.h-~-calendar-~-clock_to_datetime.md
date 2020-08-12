```c++
constexpr datetime_type clock_to_datetime(const clock_type &clock, const timezone_type &timezone = UTC) noexcept;
```

### Description

Converts [clock_type][calendar::clock_type] to [datetime_type][calendar::datetime_type].

### Parameters

(Mandatory)
- ```clock```

(Optional)
- ```timezone```

### Return value

If the specified ```clock``` and ```timezone``` represents a valid date/time, then returns a valid [ISO 8601] [datetime_type][calendar::datetime_type], else returns a default initialized [datetime_type][calendar::datetime_type].

### Exceptions

Never throws exception.

### See also

- [ISO 8601]
- [calendar::clock_type]
- [calendar::datetime_to_clock]
- [calendar::datetime_type]
- [calendar::timezone_type]
- [namespace calendar]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[calendar::clock_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-clock_type
[calendar::datetime_to_clock]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-datetime_to_clock
[calendar::datetime_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-datetime_type
[calendar::timezone_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-timezone_type
[namespace calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-calendar
