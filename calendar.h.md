```cpp
#include <JLC/calendar.h>
```

### Description

Utility for ISO 8601 date/time, period and interval manipulation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` and ```<ctype>``` provide additional features.

### Content

| Name               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[calendar \| calendar.h : calendar]] | Defines the namespace ```calendar``` and provides types, constants, exceptions and utility functions for calendar algorithm. |
| [[date \| calendar.h : date]] | Defines the namespace ```date``` and provides types, constants, exceptions and utility functions for date/time manipulation. |
| [[Date \| array.h : date : date]] | Defines the class ```Date``` and provides date methods.                          |
| [[interval \| calendar.h : interval]] | Defines the namespace ```interval``` and provides types, constants, exceptions and utility functions for interval manipulation. |
| [[Interval \| array.h : interval : interval]] | Defines the class ```Interval``` and provides interval methods.      |
| [[period \| calendar.h : period]] | Defines the namespace ```period``` and provides types, constants, exceptions and utility functions for period manipulation. |
| [[Period \| array.h : period : period]] | Defines the class ```Period``` and provides period methods.                |
