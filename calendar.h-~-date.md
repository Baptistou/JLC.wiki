```cpp
namespace date { /* declarations */ }
```

### Description

Defines the namespace ```date``` and provides types, constants, exceptions and utility functions for date/time manipulation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` enables character sequence functions.

### Member types

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [constant_type]         | Defines [Date] constant type.                                                              |
| [Date]                  | Defines a container class of a date/time representation.                                   |
| [exception][exceptions] | Defines [Date] exception.                                                                  |
| [invalid_format][exceptions] | Defines [Date] exception.                                                             |
| [not_a_date][exceptions] | Defines [Date] exception.                                                                 |
| [null_type]             | Defines type to build a default [Date] object.                                             |

### Member functions

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [operator""][literals]  | (EXPERIMENTAL) Returns a [Date] object from literal.                                       |

### Member namespaces

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [constants]             | Contains all date constants.                                                               |
| [literals]              | (EXPERIMENTAL) Contains all literal operators.                                             |

### See also

- [ISO 8601]
- [calendar]

[Date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-Date
[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h
[constant_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-constant_type
[constants]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-constant_type
[exceptions]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-exceptions
[literals]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-literals
[null_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-null_type
