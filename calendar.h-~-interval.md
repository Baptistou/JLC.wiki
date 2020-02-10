```cpp
namespace interval { /* declarations */ }
```

### Description

Defines the namespace ```interval``` and provides types, constants, exceptions and utility functions for interval manipulation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` enables character sequence functions.

### Member types

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[category_type \| calendar.h : interval : category_type]] | Defines ```Interval``` category type.                   |
| [[constant_type \| calendar.h : interval : constant_type]] | Defines ```Interval``` constant type.                   |
| [[Interval \| calendar.h : interval : Interval]] | Defines a container class of a range of date/time representations. |
| [[empty_interval \| calendar.h : exceptions]]    | Defines ```Interval``` exception.                                 |
| [[empty_type \| calendar.h : interval : empty_type]] | Defines type to build a default ```Interval``` object.        |
| [[exception \| calendar.h : exceptions]]         | Defines ```Interval``` exception.                                 |
| [[not_an_interval \| calendar.h : exceptions]]   | Defines ```Interval``` exception.                                 |

### Member functions

None.

### Member namespaces

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[category \| calendar.h : interval : category_type]] | Contains all interval categories.                            |
| [[constants \| calendar.h : interval : constant_type]] | Contains all interval constants.                            |

### See also

- [[calendar.h]]
- [[calendar.h : interval : Interval]]
- https://en.wikipedia.org/wiki/Interval_(mathematics)
