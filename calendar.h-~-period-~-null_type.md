```cpp
typedef /* implementation defined */ null_type;
static constexpr null_type null = null_type();
```

### Description

Defines type to build a default ```Period``` object.

### Examples

The following statements are equivalent but the first better expresses the intent :
```cpp
Period period1 = period::null;                     //null period equals to null date
Period period2 = {};                               //C++11 default initialization
Period period3 = Period();                         //default period
Period period4 = Period(calendar::clock_type());   //default clock equals to 0
Period period5 = Period(0LL);                      //call clock constructor with duration of 0
Period period6 = Period("PT0S");                   //ISO 8601
```

### See also

- [[calendar.h ~ period]]
- [[calendar.h ~ date ~ null_type]]
- https://en.wikipedia.org/wiki/ISO_8601
