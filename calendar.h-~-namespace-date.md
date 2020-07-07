```c++
namespace date { /* declarations */ }
```

### Description

Defines the namespace ```date``` and provides types, constants, exceptions and utility functions for date/time manipulation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` and ```<ctime>``` enables character sequence and local time functions.

### Member types

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [class Date]            | Defines a container class of a date/time representation.                                   |
| [constant_type]         | Defines [class Date] constant type.                                                        |
| [exception][exceptions] | Defines [class Date] exception.                                                            |
| [invalid_format][exceptions] | Defines [class Date] exception.                                                       |
| [not_a_date][exceptions] | Defines [class Date] exception.                                                           |
| [null_type]             | Defines type to build a default [class Date] object.                                       |

### Member functions

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [operator""][literals]  | (EXPERIMENTAL) Returns a [class Date] object from literal.                                 |

### Member namespaces

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [constants]             | Contains all [class Date] constants.                                                       |
| [literals]              | (EXPERIMENTAL) Contains all literal operators.                                             |

### See also

- [ISO 8601]
- [calendar]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h
[class Date]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-class-Date
[constant_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-constant_type
[constants]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-constant_type
[exceptions]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-exceptions
[literals]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-literals
[null_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-null_type
