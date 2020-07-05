```c++
typedef /* implementation defined */ empty_type;
static constexpr empty_type empty = empty_type();
```

### Description

Defines type to build a default [class Interval] object.

An empty [interval][class Interval] is one of the following :
- [a,a[ = ø
- ]a,a] = ø
- ]a,a[ = ø
- a>b => [a,b] = ø

An empty [interval][class Interval] is not in a valid state thus its manipulation might throw [empty_interval][exceptions] exception.

### Examples

The following statements are equivalent but the first better expresses the intent.

```c++
Interval interval1 = interval::empty;   //empty interval
Interval interval2 = {};                //C++11 default initialization
Interval interval3 = Interval();        //default interval
```

### See also

- [calendar exceptions][exceptions]
- [class Interval]
- [namespace interval]
- https://en.wikipedia.org/wiki/Interval_(mathematics)

[class Interval]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-class-Interval
[exceptions]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-exceptions
[namespace interval]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-interval
