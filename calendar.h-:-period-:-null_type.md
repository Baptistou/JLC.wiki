```cpp
typedef /* implementation defined */ null_type;
static constexpr null_type null = null_type();
```

### Description

Defines type to build a default ```Period``` object.

### Examples

The following statements are equivalent but the first better expresses the intent :
```cpp
constexpr Period period1 = period::null;                     //null period equals to null date
constexpr Period period2 = Period();                         //default period
constexpr Period period3 = Period(calendar::clock_type());   //default clock equals to 0
constexpr Period period4 = Period(0LL);                      //call clock constructor with duration of 0
constexpr Period period5 = {};                               //C++11 default initialization
```

### See also

* [[calendar.h : period]]
* [[calendar.h : date : null_type]]
