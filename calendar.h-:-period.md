```cpp
namespace period { /* declarations */ }
```

### Description

Defines the namespace ```period``` and provides types, constants, exceptions and utility functions for period manipulation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` enables character sequence functions.

### Member types

| Name               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[constant_type \| calendar.h : period : constant_type]] | Defines ```Period``` constant type.                       |
| [[Period \| calendar.h : period : Period]] | Defines a container class of a period/duration representation.           |
| [[exception \| calendar.h : exceptions]] | Defines ```Period``` exception.                                           |
| [[invalid_format \| calendar.h : exceptions]] | Defines ```Period``` exception.                                      |
| [[not_a_period \| calendar.h : exceptions]] | Defines ```Period``` exception.                                        |
| [[null_type \| calendar.h : period : null_type]] | Defines type to build a default ```Period``` object.              |

### Member functions

| Name               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[operator"" \| calendar.h : period : literals]] | (EXPERIMENTAL) Returns a ```Period``` object from literal.        |

### Member namespaces

| Name               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[constants \| calendar.h : period : constant_type]] | Contains all period constants.                                |
| [[literals \| calendar.h : period : literals]] | (EXPERIMENTAL) Contains all literal operators.                      |

### See also

* [[calendar.h]]
* [[calendar.h : period : Period]]
* https://en.wikipedia.org/wiki/ISO_8601
