```c++
constexpr bool is_timezone(int utctz) noexcept;
bool is_timezone(const char *str) noexcept;
```

### Description

Returns true if the specified [UTC time zone] offset is valid [ISO 8601].

An [ISO 8601] valid time zone offset is a signed (+ or -) integer containing 1 to 4 digits, 2 digits representing hour offset in a range from -18 to +18 followed by 2 digits representing minute offset which must equals 00, 15, 30 or 45.

For example :
- ```+0```, ```+100```, ```-315```, ```+1230```, ```-945``` are valid time zone offsets.
- ```+1```, ```+10```, ```+123```, ```+1234```, ```-1900```, ```+1900``` are not valid time zone offsets.
- ```-0500``` is in octal base thus not a valid time zone offset.

However, the string representation is always interpreted as decimal, thus ```"-0500"``` is a valid time zone offset.

### Requirements

```<cstring>``` enables the character sequence function.

### Parameters

(Mandatory)
- ```utctz``` --> [UTC time zone] offset.
- ```str``` --> String representation of a time zone.

### Return value

If the specified [UTC time zone] offset is valid [ISO 8601], then returns true, else returns false.

### Exceptions

Never throws exception.

### Examples

```c++
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;

int main(){
    std::cout << std::boolalpha;
    std::cout << calendar::is_timezone(+1) << std::endl;
    std::cout << calendar::is_timezone(+10) << std::endl;
    std::cout << calendar::is_timezone(+123) << std::endl;
    std::cout << calendar::is_timezone(+1234) << std::endl;
    std::cout << calendar::is_timezone(-1900) << std::endl;
    std::cout << calendar::is_timezone(+1900) << std::endl;
    std::cout << calendar::is_timezone(-0500) << std::endl;
    std::cout << calendar::is_timezone(+0) << std::endl;
    std::cout << calendar::is_timezone(+100) << std::endl;
    std::cout << calendar::is_timezone(-315) << std::endl;
    std::cout << calendar::is_timezone(+1230) << std::endl;
    std::cout << calendar::is_timezone(-945) << std::endl;
    std::cout << calendar::is_timezone("test") << std::endl;
    std::cout << calendar::is_timezone("0") << std::endl;
    std::cout << calendar::is_timezone("+0") << std::endl;
    std::cout << calendar::is_timezone("-0500") << std::endl;
}
```

```
false
false
false
false
false
false
false
true
true
true
true
true
false
false
true
true
```

### See also

- [ISO 8601]
- [UTC time zone]
- [calendar::datetime_type]
- [namespace calendar]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[UTC time zone]: https://en.wikipedia.org/wiki/Time_zone
[calendar::datetime_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-calendar-~-datetime_type
[namespace calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-calendar
