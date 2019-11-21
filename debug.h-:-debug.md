```cpp
namespace debug { /* ... */ }
```

### Description

Defines the namespace ```debug``` and provides utility functions for I/O manipulation.

### Requirements

The standard library ```<iostream>``` must be included.

### Member types

```cpp
enum flag_type { off, on, level1=1, level2=2, level3=3 };
```

### Member functions

| Name               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[disable \| debug.h : debug : disable]] | Sets debug flag to ```debug::off``` in iostream.                          |
| [[enable \| debug.h : debug : enable]] | Sets debug flag to ```debug::on``` in iostream.                             |
| [[except_on_fail \| debug.h : debug : except_on_fail]] | Enables iostream exceptions on ```std::badbit``` and ```std::failbit```. |
| [[noexcept_on_fail \| debug.h : debug : noexcept_on_fail]] | Disables iostream exceptions.                           |
| [[flag \| debug.h : debug : flag]] | Allocates and accesses debug flag from iostream.                                |
| [[init \| debug.h : debug : init]] | Initializes iostream to its default state.                                      |
| [[level \| debug.h : debug : level]] | Sets debug flag to the specified level in iostream.                           |
| [[reset \| debug.h : debug : reset]] | Resets current iostream state to its previously saved state.                  |
| [[save \| debug.h : debug : save]] | Saves current iostream state.                                                   |

### See also

* [[debug.h]]
* https://en.cppreference.com/w/cpp/io
