```c++
#include <JLC/stack.h>
```

### Description

Definition of LIFO container class extending Collection.

LIFO = Last In First Out.
A stack is a constrained set of elements similar to a list but provides a subset of setter methods ([push] and [pop]) and gives only access to its last element.
Zero-sized stacks are valid but cannot be dereferenced.
Once modifications are completed, a stack can then be transformed into a [stream] to perform search and sorting operations.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<iterator>```, ```<stdexcept>```, ```<JLC/debug.h>```, ```<JLC/functions.h>``` and ```<JLC/collection.h>``` must be included.
- (Optional) ```<functional>``` and ```<initializer_list>``` provide additional features from C++11.

### Content

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [stack]                 | Defines the namespace ```stack``` and provides types, constants, exceptions and utility functions for stack manipulation. |
| [Stack]                 | Defines the class ```Stack``` and provides stack methods.                                  |
| [collectors]            | Provides classes for [stream] collect operations.                                          |

### See also

- [collection]
- [queue]
- [stream]

[Stack]: https://github.com/Baptistou/JLC/wiki/stack.h-~-stack-~-Stack
[collection]: https://github.com/Baptistou/JLC/wiki/collection.h
[collectors]: https://github.com/Baptistou/JLC/wiki/collection.h-~-collectors
[pop]: https://github.com/Baptistou/JLC/wiki/stack.h-~-stack-~-pop
[push]: https://github.com/Baptistou/JLC/wiki/stack.h-~-stack-~-push
[queue]: https://github.com/Baptistou/JLC/wiki/queue.h
[stack]: https://github.com/Baptistou/JLC/wiki/stack.h-~-stack
[stream]: https://github.com/Baptistou/JLC/wiki/stream.h
