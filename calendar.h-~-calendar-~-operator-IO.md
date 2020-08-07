```c++
//Input stream operators
std::istream& operator>>(std::istream &in, year_type &year);
std::istream& operator>>(std::istream &in, month_type &month);
std::istream& operator>>(std::istream &in, week_of_year_type &yweek);
std::istream& operator>>(std::istream &in, week_of_month_type &mweek);
std::istream& operator>>(std::istream &in, day_of_year_type &yday);
std::istream& operator>>(std::istream &in, day_of_month_type &mday);
std::istream& operator>>(std::istream &in, day_of_week_type &wday);
std::istream& operator>>(std::istream &in, hour_type &hour);
std::istream& operator>>(std::istream &in, minute_type &minute);
std::istream& operator>>(std::istream &in, second_type &second);
std::istream& operator>>(std::istream &in, milli_type &milli);
std::istream& operator>>(std::istream &in, timezone_type &timezone);

//Output stream operators
std::ostream& operator<<(std::ostream &out, const year_type &year);
std::ostream& operator<<(std::ostream &out, const month_type &month);
std::ostream& operator<<(std::ostream &out, const day_of_month_type &mday);
std::ostream& operator<<(std::ostream &out, const day_of_week_type &wday);
std::ostream& operator<<(std::ostream &out, const hour_type &hour);
std::ostream& operator<<(std::ostream &out, const minute_type &minute);
std::ostream& operator<<(std::ostream &out, const second_type &second);
std::ostream& operator<<(std::ostream &out, const milli_type &milli);
std::ostream& operator<<(std::ostream &out, const timezone_type &timezone);
```

### Description

I/O stream operators for calendar types.

### Parameters

(Mandatory)
- ```in``` --> A reference to an input stream
- ```out``` --> A reference to an output stream
- ```year``` --> Year
- ```month``` --> Month
- ```yweek``` --> Week of year
- ```mweek``` --> Week of month
- ```yday``` --> Day of year
- ```mday``` --> Day of month
- ```wday``` --> Day of week
- ```hour``` --> Hour
- ```min``` --> Minute
- ```sec``` --> Second
- ```milli``` --> Millisecond
- ```utctz``` --> [UTC time zone] offset

### Return value

A reference to the specified I/O stream.

### Exceptions

If input stream exceptions are enabled and set to ```std::failbit```, then throws exception ```std::ios_base::failure``` if the input value does not fulfill all preconditions of the corresponding type.
Otherwise, may throw exception if I/O stream access fails.

### Examples

This operators permits to output a human readable date such as below.

```c++
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;
using calendar::operator<<;

int main(){
    const Date today = Date::now();
    std::cout << "Today is "
        << today.day_of_week() << " "
        << today.day_of_month() << " "
        << today.month() << " "
        << today.year() << std::endl;
}
```

```
Today is Wednesday 1st April 2020
```

It is also possible to overload these operators in order to provide custom formatting or translations for example.

```c++
#include <iostream>
#include <JLC/JLC.h>
using namespace JLC;

//Internationalization
namespace i18n::english {
    using calendar::operator<<;
}

namespace i18n::french {
    //Default formatting for years
    using calendar::year::operator<<;
    
    std::ostream& operator<<(std::ostream &out, const calendar::month_type &month){
        switch(month){
        using namespace calendar::month;
        case january : return out << "Janvier";
        case february : return out << "Février";
        case march : return out << "Mars";
        case april : return out << "Avril";
        case may : return out << "Mai";
        case june : return out << "Juin";
        case july : return out << "Juillet";
        case august : return out << "Août";
        case september : return out << "Septembre";
        case october : return out << "Octobre";
        case november : return out << "Novembre";
        case december : return out << "Décembre";
        default : return out << "(N/A)";}
    }

    std::ostream& operator<<(std::ostream &out, const calendar::day_of_week_type &wday){
        switch(wday){
        using namespace calendar::day_of_week;
        case monday : return out << "Lundi";
        case tuesday : return out << "Mardi";
        case wednesday : return out << "Mercredi";
        case thursday : return out << "Jeudi";
        case friday : return out << "Vendredi";
        case saturday : return out << "Samedi";
        case sunday : return out << "Dimanche";
        default : return out << "(N/A)";}
    }
}

int main(){
    using namespace i18n::french;
    const Date today = Date::now();
    std::cout << "Aujourd'hui nous somme le "
        << today.day_of_week() << " "
        << today.day_of_month() << " "
        << today.month() << " "
        << today.year() << std::endl;
}
```

```
Aujourd'hui nous somme le Mercredi 1 Avril 2020
```

### See also

- [ISO 8601]
- [UTC time zone]
- [namespace calendar]

[ISO 8601]: https://en.wikipedia.org/wiki/ISO_8601
[UTC time zone]: https://en.wikipedia.org/wiki/Time_zone
[namespace calendar]: https://github.com/Baptistou/JLC/wiki/calendar.h-~-namespace-calendar
