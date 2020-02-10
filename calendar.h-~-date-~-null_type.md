```cpp
typedef /* implementation defined */ null_type;
static constexpr null_type null = null_type();
```

### Description

Defines type to build a default ```Date``` object.

### Examples

The following statements are equivalent but the first better expresses the intent :
```cpp
Date date1 = date::null;                     //null date equals to null period
Date date2 = {};                             //C++11 default initialization
Date date3 = Date();                         //default date
Date date4 = Date(calendar::clock_type());   //default clock equals to 0
Date date5 = Date(0LL);                      //call clock constructor with duration of 0
Date date6 = Date(1);                        //call date/time constructor with year 0001
Date date7 = Date("0001-01-01");             //ISO 8601
```

### See also

- [[calendar.h : date]]
- [[calendar.h : period : null_type]]
- https://en.wikipedia.org/wiki/ISO_8601
