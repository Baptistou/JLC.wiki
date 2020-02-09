```cpp
#include <JLC/stack.h>
```

### Description

Definition of LIFO container class extending Collection.

LIFO = Last In First Out.
A stack is a constrained set of elements similar to a list but provides a subset of setter methods ([[push | stack.h : stack : push]] and [[pop | stack.h : stack : pop]]) and gives only access to its last element.
Zero-sized stacks are valid but cannot be dereferenced.
Once modifications are completed, a stack can then be transformed into a [[stream | stream.h : stream : stream]] to perform search and sorting operations.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<iterator>```, ```<stdexcept>```, ```<JLC/debug.h>```, ```<JLC/functions.h>``` and ```<JLC/collection.h>``` must be included.
- (Optional) ```<functional>``` and ```<initializer_list>``` provide additional features from C++11.

### Content

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[stack \| stack.h : stack]]                     | Defines the namespace ```stack``` and provides types, constants, exceptions and utility functions for stack manipulation. |
| [[Stack \| stack.h : stack : Stack]]             | Defines the class ```Stack``` and provides stack methods.         |
| [[collectors \| collection.h : collectors]]      | Provides classes for stream collect operations.                   |

### See also

- [[collection.h]]
- [[queue.h]]
- [[stream.h]]
