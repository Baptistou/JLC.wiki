```cpp
namespace date { /* declarations */ }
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
| [[Date \| calendar.h : date : Date]] | Defines a container class of a date/time representation.                       |
| [[exception \| calendar.h : exceptions]] | Defines ```Date``` exception.                                             |
| [[invalid_format \| calendar.h : exceptions]] | Defines ```Date``` exception.                                        |
| [[not_a_date \| calendar.h : exceptions]] | Defines ```Date``` exception.                                            |
| [[null_type \| calendar.h : date : null_type]] | Defines type to build a default ```Date``` object.                  |

### Member functions

| Name               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[operator"" \| calendar.h : date : literals]] | (EXPERIMENTAL) Returns a ```Date``` object from literal.            |

### Member namespaces

| Name               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[constants \| calendar.h : date : constant_type]] | Contains all date constants.                                    |
| [[literals \| calendar.h : date : literals]] | (EXPERIMENTAL) Contains all literal operators.                        |

### See also

* [[calendar.h]]
* [[calendar.h : date : Date]]
* https://en.wikipedia.org/wiki/ISO_8601
