```c++
namespace interval::category { typedef /* implementation defined */ category_type; }
```

### Description

Defines typename ```category_type``` and interval categories.

### Constants

The following constants are accessible through namespaces ```interval``` and ```interval::category```.

| Name               | Value              | Description                                                                |
|--------------------|--------------------|----------------------------------------------------------------------------|
| open               | ```0b00```         | Represents an open interval ```]a,b[ = {x \| a < x < b}```.                |
| half_right         | ```0b01```         | Represents a right-closed interval ```]a,b] = {x \| a < x ≤ b}```.         |
| half_left          | ```0b10```         | Represents a left-closed interval ```[a,b[ = {x \| a ≤ x < b}```.          |
| closed             | ```0b11```         | Represents a closed interval ```[a,b] = {x \| a ≤ x ≤ b}```.               |

### Examples

```c++
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;

int main(){
    using namespace interval::category;
    constexpr Date begin = Date(1,2,3), end = Date(4,5,6);
    constexpr Interval interval1 = Interval(begin,end,open);
    constexpr Interval interval2 = Interval(begin,end,half_right);
    constexpr Interval interval3 = Interval(begin,end,half_left);
    constexpr Interval interval4 = Interval(begin,end,closed);
    std::cout << interval1 << std::endl;
    std::cout << interval2 << std::endl;
    std::cout << interval3 << std::endl;
    std::cout << interval4 << std::endl;
}
```

```
0001-02-03T00:00:00.001+0000 => 0004-05-05T23:59:59.999+0000
0001-02-03T00:00:00.001+0000 => 0004-05-06T00:00:00+0000
0001-02-03T00:00:00+0000 => 0004-05-05T23:59:59.999+0000
0001-02-03T00:00:00+0000 => 0004-05-06T00:00:00+0000
```

### See also

- [namespace interval]
- https://en.wikipedia.org/wiki/Interval_(mathematics)

[namespace interval]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-interval
