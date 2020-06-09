```cpp
namespace debug { /* declarations */ }
```

### Description

Defines the namespace ```debug``` and provides utility functions for I/O manipulation.

### Requirements

The standard library ```<iostream>``` must be included.

### Member types

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [flag_type]             | Defines debug I/O flags.                                                                   |

### Member functions

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [disable]               | Sets debug flag to ```debug::off``` in iostream.                                           |
| [enable]                | Sets debug flag to ```debug::on``` in iostream.                                            |
| [except_on_fail]        | Enables iostream exceptions on states ```std::badbit``` and ```std::failbit```.            |
| [noexcept_on_fail]      | Disables iostream exceptions.                                                              |
| [flag]                  | Allocates and accesses debug flag from iostream.                                           |
| [init]                  | Initializes iostream properties to their default value.                                    |
| [level]                 | Sets debug flag to the specified level in iostream.                                        |
| [reset]                 | Resets current iostream properties to their previously saved value.                        |
| [save]                  | Saves current iostream properties.                                                         |
| [verify]                | Checks and clears I/O state then flushes input stream.                                     |

### Member namespaces

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [flags]                 | Contains [flag_type].                                                                      |

### See also

- [debug]
- https://en.cppreference.com/w/cpp/io

[debug]: https://github.com/Baptistou/JLC/wiki/debug.h
[disable]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-disable
[enable]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-enable
[except_on_fail]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-except_on_fail
[flag]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-flag
[flag_type]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-flag_type
[flags]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-flag_type
[init]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-init
[level]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-level
[noexcept_on_fail]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-noexcept_on_fail
[reset]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-reset
[save]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-save
[verify]: https://github.com/Baptistou/JLC/wiki/debug.h-~-debug-~-verify
