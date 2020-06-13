```c++
#include <JLC/list.h>
```

### Description

Definition of variable-size iterable container class extending Collection.

The main purpose of class List is to provide setter methods to build, modify or shrink an index-based set of elements.
Elements are accessible through the bracket operator ```[]``` at unique index within list starting from ```0``` to ```size-1```.
Zero-sized lists are valid but cannot be dereferenced.
Once modifications are completed, a list can then be transformed into a [stream] to perform search and sorting operations.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<iterator>```, ```<stdexcept>```, ```<JLC/debug.h>```, ```<JLC/functions.h>``` and ```<JLC/collection.h>``` must be included.
- (Optional) ```<functional>``` and ```<initializer_list>``` provide additional features from C++11.

### Content

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [list]                  | Defines the namespace ```list``` and provides types, constants, exceptions and utility functions for list manipulation. |
| [List]                  | Defines the class ```List``` and provides list methods.                                    |
| [collectors]            | Provides classes for [stream] collect operations.                                          |

### See also

- [collection]
- [stream]

[List]: https://github.com/Baptistou/JLC/wiki/list.h-~-list-~-List
[collection]: https://github.com/Baptistou/JLC/wiki/collection.h
[collectors]: https://github.com/Baptistou/JLC/wiki/collection.h-~-collectors
[list]: https://github.com/Baptistou/JLC/wiki/list.h-~-list
[stream]: https://github.com/Baptistou/JLC/wiki/stream.h
