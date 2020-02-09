```cpp
typedef /* implementation defined */ empty_type;
static constexpr empty_type empty = empty_type();
```

### Description

Defines type to build a default ```Interval``` object.

### Examples

The following statements are equivalent but the first better expresses the intent :
```cpp
Interval interval1 = interval::empty;   //empty interval
Interval interval2 = {};                //C++11 default initialization
Interval interval3 = Interval();        //default interval
```

### See also

- [[calendar.h : interval]]
- https://en.wikipedia.org/wiki/Interval_(mathematics)
