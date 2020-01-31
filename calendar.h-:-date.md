```cpp
namespace date { /* ... */ }
```

### Description

Defines the namespace ```date``` and provides types, constants, exceptions and utility functions for date/time manipulation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` enables character sequence functions.

### Member types

| Name               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[constant_type \| calendar.h : date : constant_type]] | Defines ```Date``` constant type.                           |
| [[Date\| calendar.h : Date]] | Defines a container class of a date/time representation.                              |
| [[null_type \| calendar.h : date : null_type]] | Defines type to build a default ```Date``` object.                  |

### Member functions

| Name               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[operator"" \| calendar.h : calendar : literals]] | (EXPERIMENTAL) Returns a ```Date``` object from literal.        |

### Member namespaces

| Name               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[constants \| calendar.h : calendar : constant_type]] | Contains all date constants.                                |
| [[literals \| calendar.h : calendar : literals]] | (EXPERIMENTAL) Contains all literal operators.                    |

### See also

* [[calendar.h]]
* [[calendar.h : Date]]
* https://en.wikipedia.org/wiki/ISO_8601
