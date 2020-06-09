```cpp
namespace period { /* declarations */ }
```

### Description

Defines the namespace ```period``` and provides types, constants, exceptions and utility functions for period manipulation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` enables character sequence functions.

### Member types

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [constant_type]         | Defines [Period] constant type.                                                            |
| [Period]                | Defines a container class of a period/duration representation.                             |
| [exception][exceptions] | Defines [Period] exception.                                                                |
| [invalid_format][exceptions] | Defines [Period] exception.                                                           |
| [not_a_period][exceptions] | Defines [Period] exception.                                                             |
| [null_type]             | Defines type to build a default [Period] object.                                           |

### Member functions

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [operator""][literals]  | (EXPERIMENTAL) Returns a [Period] object from literal.                                     |

### Member namespaces

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [constants]             | Contains all period constants.                                                             |
| [literals]              | (EXPERIMENTAL) Contains all literal operators.                                             |

### See also

- [ISO 8601]
- [calendar]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[Period]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-Period
[calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h
[constant_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-constant_type
[constants]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-constant_type
[exceptions]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-exceptions
[literals]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-literals
[null_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-period-~-null_type
