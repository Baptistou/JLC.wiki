```cpp
#include <JLC/collection.h>
```

### Description

Definition of variable-size iterable container class implemented as singly-linked node list.

A collection holds a specific number of elements that can be expanded or contracted dynamically during object life time.
It exists multiple types derived from collection such as [[list|list.h]], [[map|map.h]], [[queue|queue.h]], [[range|range.h]], [[set|set.h]], [[stack|stack.h]] and [[stream|stream.h]] which provide different features and serve each a specific case.
Element access time increases with collection size but insert and remove operations are faster than for example [[array|array.h]].
Elements are accessible through different methods at unique index or unique key depending on the collection type.
Zero-sized collections are valid but cannot be dereferenced.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<iterator>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<functional>``` and ```<initializer_list>``` provide additional features from C++11.

### Content

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[collection \| collection.h : collection]]      | Defines the namespace ```collection``` and provides types, constants, exceptions and utility functions for collection manipulation. |
| [[Collection \| collection.h : collection : collection]] | Defines the class ```Collection``` and provides collection methods. |
| [[collectors \| collection.h : collectors]]      | Defines the namespace ```collectors``` and provides classes for stream collect operations. |
| [[linkednode \| collection.h : linkednode]]      | Defines the namespace ```linkednode``` and provides utility functions for linked node manipulation. |
| [[LinkedNode \| collection.h : linkednode: linkednode]] | Defines the class ```LinkedNode``` and provides linked node methods. |

### See also

- [[array.h]]
