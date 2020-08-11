```c++
constexpr clock_type multiply(const clock_type &left, const clock_type &right) noexcept;
constexpr clock_type multiply(const datetime_type &left, const clock_type &right) noexcept;
constexpr clock_type multiply(const clock_type &left, const datetime_type &right) noexcept;
```

### Description

Multiply operation on [clock_type][calendar::clock_type] and [datetime_type][calendar::datetime_type].

### Parameters

(Mandatory)
- ```left```
- ```rigth```

### Return value

If ```left``` and ```right``` can be multiplied without overflow, then returns ```left*right``` else returns ```CLOCK_NAN```.
If ```left``` or ```right``` are [datetime_type][calendar::datetime_type], then calendar constraints are taken into account.

### Exceptions

Never throws exception.

### See also

- [calendar::clock_type]
- [calendar::datetime_type]
- [calendar::divide]
- [namespace calendar]

[calendar::clock_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-clock_type
[calendar::datetime_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-datetime_type
[calendar::divide]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-divide
[namespace calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-calendar
