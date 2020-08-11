```c++
constexpr clock_type divide(const clock_type &left, const clock_type &right) noexcept;
```

### Description

Division operation on [clock_type][calendar::clock_type].

### Parameters

(Mandatory)
- ```left```
- ```rigth```

### Return value

If ```left``` and ```right``` are different than ```CLOCK_NAN``` and ```right``` is non null, then returns ```left/right``` else returns ```CLOCK_NAN```.

### Exceptions

Never throws exception.

### See also

- [calendar::clock_type]
- [calendar::modulo]
- [namespace calendar]

[calendar::clock_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-clock_type
[calendar::modulo]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-modulo
[namespace calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-calendar
