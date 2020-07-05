```c++
#include <JLC/queue.h>
```

### Description

Definition of FIFO container class extending Collection.

FIFO = First In First Out.
A queue is a constrained set of elements similar to a list but provides a subset of setter methods ([queue::push] and [queue::shift]) and gives only access to its first element.
Zero-sized queues are valid but cannot be dereferenced.
Once modifications are completed, a queue can then be transformed into a [stream] to perform search and sorting operations.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<iterator>```, ```<stdexcept>```, ```<JLC/debug.h>```, ```<JLC/functions.h>``` and ```<JLC/collection.h>``` must be included.
- (Optional) ```<functional>``` and ```<initializer_list>``` provide additional features from C++11.

### Content

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [class Queue]           | Defines the class ```Queue``` and provides queue methods.                                  |
| [namespace queue]       | Defines the namespace ```queue``` and provides types, constants, exceptions and utility functions for queue manipulation. |

### See also

- [collection]
- [stack]
- [stream]

[class Queue]: https://github.com/Baptistou/JLC/wiki/queue.h-~-class-Queue
[collection]: https://github.com/Baptistou/JLC/wiki/collection.h
[namespace queue]: https://github.com/Baptistou/JLC/wiki/queue.h-~-namespace-queue
[queue::push]: https://github.com/Baptistou/JLC/wiki/queue.h-~-queue-~-push
[queue::shift]: https://github.com/Baptistou/JLC/wiki/queue.h-~-queue-~-shift
[stack]: https://github.com/Baptistou/JLC/wiki/stack.h
[stream]: https://github.com/Baptistou/JLC/wiki/stream.h
