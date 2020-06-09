```cpp
#include <JLC/collection.h>
```

### Description

Definition of variable-size iterable container class implemented as singly-linked node list.

A collection holds a specific number of elements that can be expanded or contracted dynamically during object life time.
It exists multiple types derived from collection such as [list], [map], [queue], [range], [set], [stack] and [stream] which provide different features and serve each a specific case.
Element access time increases with collection size but insert and remove operations are faster than for example [array].
Elements are accessible through different methods at unique index or unique key depending on the collection type.
Zero-sized collections are valid but cannot be dereferenced.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<iterator>```, ```<stdexcept>```, ```<JLC/debug.h>``` and ```<JLC/functions.h>``` must be included.
- (Optional) ```<functional>``` and ```<initializer_list>``` provide additional features from C++11.

### Content

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [collection]            | Defines the namespace ```collection``` and provides types, constants, exceptions and utility functions for collection manipulation. |
| [Collection]           | Defines the class ```Collection``` and provides collection methods.                         |
| [collectors]           | Defines the namespace ```collectors``` and provides classes for stream collect operations.  |
| [linkednode]           | Defines the namespace ```linkednode``` and provides utility functions for linked node manipulation. |
| [LinkedNode]           | Defines the class ```LinkedNode``` and provides linked node methods.                        |

### See also

- [array]
- [list]
- [map]
- [queue]
- [range]
- [set]
- [stack]
- [stream]

[Collection]: https://github.com/Baptistou/JLC/wiki/collection.h-~-collection-~-Collection
[LinkedNode]: https://github.com/Baptistou/JLC/wiki/collection.h-~-linkednode-~-LinkedNode
[array]: https://github.com/Baptistou/JLC/wiki/array.h
[collection]: https://github.com/Baptistou/JLC/wiki/collection.h-~-collection
[collectors]: https://github.com/Baptistou/JLC/wiki/collection.h-~-collectors
[linkednode]: https://github.com/Baptistou/JLC/wiki/collection.h-~-linkednode
[list]: https://github.com/Baptistou/JLC/wiki/list.h
[map]: https://github.com/Baptistou/JLC/wiki/map.h
[queue]: https://github.com/Baptistou/JLC/wiki/queue.h
[range]: https://github.com/Baptistou/JLC/wiki/range.h
[set]: https://github.com/Baptistou/JLC/wiki/set.h
[stack]: https://github.com/Baptistou/JLC/wiki/stack.h
[stream]: https://github.com/Baptistou/JLC/wiki/stream.h
