```c++
constexpr bool is_datetime(const datetime_type &datetime) noexcept;
constexpr bool is_datetime(int year, int month, int day, int hour, int min, int sec, int milli, int utctz) noexcept;
bool is_datetime(const char *str) noexcept;
```

### Description

Returns true if the specified date/time representation is valid [ISO 8601].

### Requirements

```<cstring>``` enables the character sequence function.

### Parameters

(Mandatory)
- ```datetime``` --> [datetime_type][calendar::datetime_type] structure.
- ```year``` --> Gregorian year.
- ```month``` --> Month in a year.
- ```day``` --> Day in a month.
- ```hour``` --> Hour in a day.
- ```min``` --> Minute in a hour.
- ```sec``` --> Second in a minute.
- ```milli``` --> Millisecond in a second.
- ```utctz``` --> [UTC time zone] offset.
- ```str``` --> String representation of a date/time.

### Return value

If the specified date/time is valid [ISO 8601], then returns true, else returns false.

### Exceptions

Never throws exception.

### Examples

```c++
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using namespace calendar::timezone;
using typename calendar::datetime_type;

int main(){
    std::cout << std::boolalpha;
    std::cout << calendar::is_datetime(datetime_type()) << std::endl;
    std::cout << calendar::is_datetime(calendar::make_datetime(2012,12,21)) << std::endl;
    std::cout << calendar::is_datetime(0,0,0,0,0,0,0,0) << std::endl;
    std::cout << calendar::is_datetime(2012,12,21,12,34,56,789,UTC+300) << std::endl;
    std::cout << calendar::is_datetime("test") << std::endl;
    std::cout << calendar::is_datetime("0000-00-00T00:00") << std::endl;
    std::cout << calendar::is_datetime("2012-12-21T12:34") << std::endl;
    std::cout << calendar::is_datetime("2012-12-21T12:34:56.789+0300") << std::endl;
}
```

```
false
true
false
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
