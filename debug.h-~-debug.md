```cpp
namespace debug { /* declarations */ }
```

### Description

Defines the namespace ```debug``` and provides utility functions for I/O manipulation.

### Requirements

The standard library ```<iostream>``` must be included.

### Member types

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[flag_type \| debug.h ~ debug ~ flag_type]]     | Defines debug I/O flags.                                          |

### Member functions

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[disable \| debug.h ~ debug ~ disable]]         | Sets debug flag to ```debug::off``` in iostream.                  |
| [[enable \| debug.h ~ debug ~ enable]]           | Sets debug flag to ```debug::on``` in iostream.                   |
| [[except_on_fail \| debug.h ~ debug ~ except_on_fail]] | Enables iostream exceptions on states ```std::badbit``` and ```std::failbit```. |
| [[noexcept_on_fail \| debug.h ~ debug ~ noexcept_on_fail]] | Disables iostream exceptions.                           |
| [[flag \| debug.h ~ debug ~ flag]]               | Allocates and accesses debug flag from iostream.                  |
| [[init \| debug.h ~ debug ~ init]]               | Initializes iostream properties to their default value.           |
| [[level \| debug.h ~ debug ~ level]]             | Sets debug flag to the specified level in iostream.               |
| [[reset \| debug.h ~ debug ~ reset]]             | Resets current iostream properties to their previously saved value. |
| [[save \| debug.h ~ debug ~ save]]               | Saves current iostream properties.                                |
| [[verify \| debug.h ~ debug ~ verify]]           | Checks and clears I/O failbit then flushes input stream.          |

### Member namespaces

| Name                                             | Description                                                       |
|--------------------------------------------------|-------------------------------------------------------------------|
| [[flags \| debug.h ~ debug ~ flag_type]]         | Contains ```flag_type```.                                         |

### See also

- [[debug.h]]
- https://en.cppreference.com/w/cpp/io
