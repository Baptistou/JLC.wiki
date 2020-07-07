```c++
namespace period { /* declarations */ }
```

### Description

Defines the namespace ```period``` and provides types, constants, exceptions and utility functions for period manipulation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` and ```<ctime>``` enables character sequence and local time functions.

### Member types

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [class Period]          | Defines a container class of a period/duration representation.                             |
| [constant_type]         | Defines [class Period] constant type.                                                      |
| [exception][exceptions] | Defines [class Period] exception.                                                          |
| [invalid_format][exceptions] | Defines [class Period] exception.                                                     |
| [not_a_period][exceptions] | Defines [class Period] exception.                                                       |
| [null_type]             | Defines type to build a default [class Period] object.                                     |

### Member functions

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [operator""][literals]  | (EXPERIMENTAL) Returns a [class Period] object from literal.                               |

### Member namespaces

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [constants]             | Contains all [class Period] constants.                                                     |
| [literals]              | (EXPERIMENTAL) Contains all literal operators.                                             |

### See also

- [ISO 8601]
- [calendar]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h
[class Period]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-class-Period
[constant_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-constant_type
[constants]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-constant_type
[exceptions]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-exceptions
[literals]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-literals
[null_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-null_type
