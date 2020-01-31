```cpp
namespace date::constants { typedef /* implementation defined */ constant_type; }
```

### Description

Defines typename ```constant_type``` and date/time constants.

### Constants

The following constants are accessible through namespaces ```calendar``` and ```calendar::constants```.

| Name               | Value              | Description                                                                |
|--------------------|--------------------|----------------------------------------------------------------------------|
| year               | ```0002-01-01T00:00:00``` | A duration of one year.                                             |
| month              | ```0001-02-01T00:00:00``` | A duration of one month.                                            |
| week               | ```0001-01-08T00:00:00``` | A duration of one week.                                             |
| day                | ```0001-01-02T00:00:00``` | A duration of one day.                                              |
| hour               | ```0001-01-01T01:00:00``` | A duration of one hour.                                             |
| minute             | ```0001-01-01T00:01:00``` | A duration of one minute.                                           |
| second             | ```0001-01-01T00:00:01``` | A duration of one second.                                           |
| milli              | ```0001-01-01T00:00:00.001``` | A duration of one millisecond.                                  |

### Examples

```Date``` constants take into consideration gregorian calendar constraints in arithmetics whereas ```Period``` constants have fixed duration.
```cpp
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;

int main(){
    //February 2000 contains 29 days
    constexpr Date date1 = Date(2000,2,1) + date::month;
    constexpr Date date2 = Date(2000,2,1) + period::month;
    std::cout << date1 << std::endl;
    std::cout << date2 << std::endl;
}
```
```
2000-03-01T00:00:00
2000-03-03T00:00:00
```

### See also

* [[calendar.h : date]]
* [[calendar.h : period : constant_type]]
