```c++
typedef /* implementation defined */ null_type;
static constexpr null_type null = null_type();
```

### Description

Defines type to build a default [class Period] object.

A period is the measurement of an interval of time between two dates.
From its mathematical definition, an interval for which the two endpoints are equal is not an interval but a singleton.
As a result, a zero or null period is an abstract concept i.e. a period of time ellapsed between two dates which are equal is not a period.

Even if a null [period][class Period] is in a valid state i.e. its manipulation will never throw exceptions as opposed to a null [string], keep in mind that it has a special meaning of "default value", "uninitialized value" or "no value".
Moreover, the [ISO 8601] representation of a null period is not specified, thus it might be represented in different ways such as ```PT0S```, ```PT0M```, ```PT0H```, ```P0D```, ```P0Y``` ect. For consistency, we use ```NULL``` to represent a null [period][class Period].

Casting a null [period][class Period] to a [date][class Date] results in a null [date][class Date] and vice-versa.

### Examples

The following statements are equivalent but the first better expresses the intent.

```c++
Period period1 = period::null;                     //null period equals to null date
Period period2 = {};                               //C++11 default initialization
Period period3 = Period();                         //default period
Period period4 = Period(calendar::clock_type());   //default clock equals to 0
Period period5 = Period(0LL);                      //call clock constructor with duration of 0
Period period6 = Period("PT0S");                   //ISO 8601
```

### See also

- [ISO 8601]
- [class Period]
- [date::null_type]
- [namespace period]
- [string]
- https://en.wikipedia.org/wiki/Interval_(mathematics)

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[class Period]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-class-Period
[date::null_type]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-date-~-null_type
[namespace period]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-period
[string]: https://github.com/Baptistou/JLC/wiki/string.h
