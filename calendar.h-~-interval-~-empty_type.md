```cpp
typedef /* implementation defined */ empty_type;
static constexpr empty_type empty = empty_type();
```

### Description

Defines type to build a default [Interval] object.

An empty interval is one of the following :
- [a,a[ = ø
- ]a,a] = ø
- ]a,a[ = ø
- a>b => [a,b] = ø

An empty interval is not in a valid state thus its manipulation might throw [empty_interval][exceptions] exception.

### Examples

The following statements are equivalent but the first better expresses the intent.

```cpp
Interval interval1 = interval::empty;   //empty interval
Interval interval2 = {};                //C++11 default initialization
Interval interval3 = Interval();        //default interval
```

### See also

- [calendar exceptions][exceptions]
- [interval namespace]
- https://en.wikipedia.org/wiki/Interval_(mathematics)

[Interval]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-interval-~-Interval
[exceptions]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-exceptions
