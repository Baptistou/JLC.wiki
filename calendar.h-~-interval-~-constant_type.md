```c++
namespace interval::constants { typedef Interval const constant_type; }
```

### Description

Defines typename ```constant_type``` and interval constants.

### Constants

The following constants are accessible through namespaces ```interval``` and ```interval::constants```.

| Name          | Value                             | Description                                                      |
|---------------|-----------------------------------|------------------------------------------------------------------|
| max           | ```292277025-08-18T07:12:55.807+0000``` | The maximum ```Date``` value of the right extremity of an [Interval]. |
| min           | ```0001-01-01T00:00:00+0000```    | The minimum ```Date``` value of the left extremity of an [Interval]. |
| minmax        | ```0001-01-01T00:00:00+0000/292277025-08-18T07:12:55.807+0000``` | The largest possible [Interval].        |

### Examples

```c++
#include <iostream>
#include "JLC.h"
using namespace JLC;

int main(){
    constexpr Interval interval1 = Interval(interval::min,Date(1,2,3));
    constexpr Interval interval2 = Interval(Date(1,2,3),interval::max);
    constexpr Interval interval3 = interval::minmax;
    std::cout << interval1 << std::endl;
    std::cout << interval2 << std::endl;
    std::cout << interval3 << std::endl;
}
```

```
0001-01-01T00:00:00+0000 => 0001-02-03T00:00:00+0000
0001-02-03T00:00:00+0000 => 292277025-08-18T07:12:55.807+0000
0001-01-01T00:00:00+0000 => 292277025-08-18T07:12:55.807+0000
```

### See also

- [date::constant_type]
- [interval namespace]
- [period::constant_type]

[date::constant_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-constant_type
[interval namespace]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval
[period::constant_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-constant_type
