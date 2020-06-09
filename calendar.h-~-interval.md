```cpp
namespace interval { /* declarations */ }
```

### Description

Defines the namespace ```interval``` and provides types, constants, exceptions and utility functions for interval manipulation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` enables character sequence functions.

### Member types

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [category_type]         | Defines [Interval] category type.                                                          |
| [constant_type]         | Defines [Interval] constant type.                                                          |
| [Interval]              | Defines a container class of a range of date/time representations.                         |
| [empty_interval][exceptions] | Defines [Interval] exception.                                                         |
| [empty_type]            | Defines type to build a default [Interval] object.                                         |
| [exception][exceptions] | Defines [Interval] exception.                                                              |
| [not_an_interval][exceptions] | Defines [Interval] exception.                                                        |

### Member functions

None.

### Member namespaces

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [category]              | Contains all interval categories.                                                          |
| [constants]             | Contains all interval constants.                                                           |

### See also

- [calendar]
- https://en.wikipedia.org/wiki/Interval_(mathematics)

[Interval]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-Interval
[calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h
[category]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-category_type
[category_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-category_type
[constant_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-constant_type
[constants]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-constant_type
[empty_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-empty_type
[exceptions]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-exceptions
