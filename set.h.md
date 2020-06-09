```cpp
#include <JLC/set.h>
```

### Description

Definition of unique-constrained container class extending Collection.

The main purpose of class Set is to provide setter methods to build a set of distinct elements i.e. elements that cannot equal another element within the same set through the operator ```==```.
Zero-sized sets are valid but cannot be dereferenced.
Once modifications are completed, a set can then be transformed into a [stream] to perform search and sorting operations.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<iterator>```, ```<stdexcept>```, ```<JLC/debug.h>```, ```<JLC/functions.h>``` and ```<JLC/collection.h>``` must be included.
- (Optional) ```<functional>``` and ```<initializer_list>``` provide additional features from C++11.

### Content

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [set]                   | Defines the namespace ```set``` and provides types, constants, exceptions and utility functions for set manipulation. |
| [Set]                   | Defines the class ```Set``` and provides set methods.                                      |
| [collectors]            | Provides classes for [stream] collect operations.                                          |

### See also

- [collection]
- [stream]

[Set]: https://github.com/Baptistou/JLC/wiki/set.h-~-set-~-Set
[collection]: https://github.com/Baptistou/JLC/wiki/collection.h
[collectors]: https://github.com/Baptistou/JLC/wiki/collection.h-~-collectors
[set]: https://github.com/Baptistou/JLC/wiki/set.h-~-set
[stream]: https://github.com/Baptistou/JLC/wiki/stream.h
