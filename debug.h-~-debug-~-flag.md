```c++
flag_type& flag(std::ios &ios);
```

### Description

Allocates and accesses debug flag from iostream.

If debug flag has not been previously set, allocates and initializes debug flag with value ```debug::off``` in ```ios``` and returns its reference.
Typical usage of this function is to output debug information inside an iostream operator overload.

### Parameters

- ```ios``` --> reference to an iostream object.

### Return value

Returns a reference to debug flag from ```ios```.

### Exceptions

If allocation fails, the iostream state is set to ```std::badbit``` which may throw ```std::ios_base::failure```.

### Examples

In the following example, we overload ```operator<<``` and display debug information according to debug flag.

```c++
#include <iostream>
#include <JLC/debug.h>

struct Object {
    int data;
    friend std::ostream& operator<<(std::ostream &out, const Object &obj){
        switch(debug::flag(out)){
        case debug::on : default :
            out << "SOME DEBUG INFO";
            out << obj.data;
            return out;
        case debug::off :
            return out << obj.data;}
    }
};
```

### See also

- [debug::flag_type]
- [namespace debug]

[debug::flag_type]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-flag_type
[namespace debug]: https://github.com/Baptistou/JLC/wiki/debug.h-~-namespace-debug
