```cpp
#include <JLC/calendar.h>
```

### Description

Utility for [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date/time, period and interval manipulation.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<cstring>``` enables character sequence functions.

### Content

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[calendar \| calendar.h ~ calendar]]            | Defines the namespace ```calendar``` and provides types, constants, exceptions and utility functions for calendar algorithm. |
| [[date \| calendar.h ~ date]]                    | Defines the namespace ```date``` and provides types, constants, exceptions and utility functions for date/time manipulation. |
| [[Date \| calendar.h ~ date ~ Date]]             | Defines a container class of a date/time representation.          |
| [[exceptions \| calendar.h ~ exceptions]]        | Provides a set of exceptions used within ```Date```, ```Interval``` and ```Period``` classes. |
| [[interval \| calendar.h ~ interval]]            | Defines the namespace ```interval``` and provides types, constants, exceptions and utility functions for interval manipulation. |
| [[Interval \| calendar.h ~ interval ~ Interval]] | Defines of a container class of a range of date/time representations. |
| [[macros \| calendar.h ~ macros]]                | Provides a set of constants as preprocessor macros.               |
| [[period \| calendar.h ~ period]]                | Defines the namespace ```period``` and provides types, constants, exceptions and utility functions for period manipulation. |
| [[Period \| calendar.h ~ period ~ Period]]       | Defines a container class of a duration/period representation.    |

### See also

- https://en.wikipedia.org/wiki/ISO_8601
