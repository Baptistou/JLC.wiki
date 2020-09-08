```c++
class Interval { /* declarations */ }
```

### Description

Defines a container class of a range of date/time representations.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` enables character sequence functions.

### Member functions

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [(constructor)]         | Constructs a new interval.                                                                 |
| (destructor)            | Destroys an interval.                                                                      |
| [is_empty]              | Returns true if interval equals [interval::empty].                                         |
| [is_singleton]          | Returns true if interval is a singleton.                                                   |
| [contains]              | Returns true if interval contains the specified date.                                      |
| [to_clock]              | Returns interval's internal clock.                                                         |
| [ISO]                   | Returns interval as [ISO 8601] string representation.                                      |
| [begin]                 | Returns interval's begin date.                                                             |
| [end]                   | Returns interval's end date.                                                               |
| [convex_union]          | Returns the convex union of two intervals.                                                 |
| [intersect]             | Returns the intersection of two intervals.                                                 |
| [swap]                  | Swaps the contents.                                                                        |

### Operators

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [operator bool]         | Returns true if interval is not empty.                                                     |
| [operator clock_type]   | Returns interval's internal clock.                                                         |
| [operator=][operator assign] | Assigns an interval.                                                                  |
| [operator== <br> operator!=][operator equals] | Compares two intervals.                                              |
| [operator>> <br> operator<<][operator IO] | I/O stream operators for intervals.                                      |

### See also

- [ISO 8601]
- [calendar]
- https://en.wikipedia.org/wiki/Interval_(mathematics)

[(constructor)]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-constructors
[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[ISO]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-ISO
[begin]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-begin
[calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h
[contains]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-contains
[convex_union]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-convex_union
[end]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-end
[intersect]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-intersect
[interval::empty]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-empty_type
[is_empty]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-is_empty
[is_singleton]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-is_singleton
[operator IO]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-operator-IO
[operator assign]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-operator-assign
[operator bool]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-operator-bool
[operator clock_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-operator-clock_type
[operator equals]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-operator-equals
[swap]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-swap
[to_clock]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-to_clock
