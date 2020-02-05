```cpp
typedef /* implementation defined */ null_type;
static constexpr null_type null = null_type();
```

### Description

Defines type to build a default ```Date``` object.

### Examples

The following statements are equivalent but the first better expresses the intent :
```cpp
constexpr Date date1 = date::null;                     //null date equals to null period
constexpr Date date2 = Date();                         //default date
constexpr Date date3 = Date(calendar::clock_type());   //default clock equals to 0
constexpr Date date4 = Date(0LL);                      //call clock constructor with duration of 0
constexpr Date date5 = Date(1);                        //call date/time constructor with year 0001
constexpr Date date6 = {};                             //C++11 default initialization
```

### See also

* [[calendar.h : date]]
* [[calendar.h : period : null_type]]
