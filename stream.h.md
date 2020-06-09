```cpp
#include <JLC/stream.h>
```

### Description

Definition of lazy-evaluable container class extending Collection.

The main purpose of class Stream is to provide methods to perform search and sorting operations on a set of elements.
Thanks to lazy evaluation, multiple operations can be chained and executed at efficient cost when collecting the result.
Zero-sized streams are valid and may be dereferenced as an [optional].

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<iterator>```, ```<stdexcept>```, ```<JLC/debug.h>```, ```<JLC/functions.h>```, ```<JLC/collection.h>``` and ```<JLC/containers.h>``` must be included.
- (Optional) ```<functional>``` and ```<initializer_list>``` provide additional features from C++11.

### Content

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [stream]                | Defines the namespace ```stream``` and provides types, constants, exceptions and utility functions for stream manipulation. |
| [Stream]                | Defines the class ```Stream``` and provides stream methods.                                |
| [collectors]            | Provides classes for stream collect operations.                                            |

### See also

- [collection]
- [optional]

[Stream]: https://github.com/Baptistou/JLC/wiki/stream.h-~-stream-~-Stream
[collection]: https://github.com/Baptistou/JLC/wiki/collection.h
[collectors]: https://github.com/Baptistou/JLC/wiki/collection.h-~-collectors
[optional]: https://github.com/Baptistou/JLC/wiki/containers.h-~-optional
[stream]: https://github.com/Baptistou/JLC/wiki/stream.h-~-stream
