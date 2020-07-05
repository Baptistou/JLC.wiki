```c++
#include <JLC/debug.h>
```

### Description

Utility for compiler diagnostics, feature tests, attributes, keywords and I/O manipulation.

```debug.h``` consists mainly of macro definitions and preprocessor directives that are used throughout all JLC files for cross-compiler and language compatibility purpose.
It also provides compiler diagnostics and I/O utility functions for debugging purpose.

### Requirements

- (Mandatory) None.
- (Optional) ```<iostream>``` provides I/O debug features.
- ```DEBUG``` macro enables diagnostics and sets default I/O init value.
- ```EXPERIMENTAL``` macro enables experimental features.

### Content

| Name                    | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| [attributes]            | Defines a set of C++ attributes as preprocessor macros in order to be compatible accross compilers and language versions. |
| [diagnostics]           | Executes pragma directives to enable a set of compiler diagnostics. |
| [feature test macros]   | Provides a set of preprocessor macros which detects the presence of C++ standard features. |
| [keywords]              | Defines a set of C++ keywords as preprocessor macros in order to be compatible with older language versions. |
| [namespace debug]       | Defines the namespace ```debug``` and provides utility functions for I/O manipulation.     |

[attributes]: https://github.com/Baptistou/JLC/wiki/debug.h-~-attributes
[diagnostics]: https://github.com/Baptistou/JLC/wiki/debug.h-~-diagnostics
[feature test macros]: https://github.com/Baptistou/JLC/wiki/debug.h-~-feature-test-macros
[keywords]: https://github.com/Baptistou/JLC/wiki/debug.h-~-keywords
[namespace debug]: https://github.com/Baptistou/JLC/wiki/debug.h-~-namespace-debug
