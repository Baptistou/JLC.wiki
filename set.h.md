```c++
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
| [class Set]             | Defines the class ```Set``` and provides set methods.                                      |
| [namespace set]         | Defines the namespace ```set``` and provides types, constants, exceptions and utility functions for set manipulation. |

### See also

- [collection]
- [stream]

[class Set]: https://github.com/Baptistou/JLC/wiki/set.h-~-class-Set
[collection]: https://github.com/Baptistou/JLC/wiki/collection.h
[namespace set]: https://github.com/Baptistou/JLC/wiki/set.h-~-namespace-set
[stream]: https://github.com/Baptistou/JLC/wiki/stream.h
