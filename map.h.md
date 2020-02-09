```cpp
#include <JLC/map.h>
```

### Description

Definition of associative container class extending Collection.

The main purpose of class Map is to provide a set of [[groups | containers.h : group : group]] i.e. a set of values associated with a unique key.
Elements are accessible through the bracket operator ```[]```, identified by their key within map.
Zero-sized maps are valid but cannot be dereferenced.
Once modifications are completed, a map can then be transformed into a [[stream | stream.h : stream : stream]] to perform search and sorting operations.

### Requirements

- (Mandatory) ```<cstdio>```, ```<cstdlib>```, ```<iostream>```, ```<iterator>```, ```<stdexcept>```, ```<JLC/debug.h>```, ```<JLC/functions.h>```, ```<JLC/collection.h>``` and ```<JLC/containers.h>``` must be included.
- (Optional) ```<functional>``` and ```<initializer_list>``` provide additional features from C++11.

### Content

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[map \| map.h : map]]                           | Defines the namespace ```map``` and provides types, constants, exceptions and utility functions for map manipulation. |
| [[Map \| map.h : map : Map]]                     | Defines the class ```Map``` and provides map methods.             |
| [[collectors \| collection.h : collectors]]      | Provides classes for stream collect operations.                   |

### See also

- [[collection.h]]
- [[containers.h]]
- [[stream.h]]
