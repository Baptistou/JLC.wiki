```cpp
#include <JLC/queue.h>
```

### Description

Definition of FIFO container class extending Collection.

FIFO = First In First Out.
A queue is a constrained set of elements similar to a list but provides a subset of setter methods ([[push | queue.h : queue : push]] and [[shift | queue.h : queue : shift]]) and gives only access to its first element.
Zero-sized queues are valid but cannot be dereferenced.
Once modifications are completed, a queue can then be transformed into a [[stream | stream.h : stream : stream]] to perform search and sorting operations.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<iterator>```, ```<stdexcept>```, ```<JLC/debug.h>```, ```<JLC/functions.h>``` and ```<JLC/collection.h>``` must be included.
- (Optional) ```<functional>``` and ```<initializer_list>``` provide additional features from C++11.

### Content

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[queue \| queue.h : queue]]                     | Defines the namespace ```queue``` and provides types, constants, exceptions and utility functions for queue manipulation. |
| [[Queue \| queue.h : queue : Queue]]             | Defines the class ```Queue``` and provides queue methods.         |
| [[collectors \| collection.h : collectors]]      | Provides classes for stream collect operations.                   |

### See also

- [[collection.h]]
- [[stack.h]]
- [[stream.h]]
