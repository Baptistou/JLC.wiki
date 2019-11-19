```cpp
#include "JLC/debug.h"
```

### Description

Utility for compiler diagnostic, feature test preprocessing, attributes and I/O manipulation.

```debug.h``` consists mainly of macro definitions and preprocessor directives that are used throughout all JLC files for cross-compiler and language compatibility purpose.
It also provides compiler diagnostics and I/O utility functions for debugging purpose.

### Requirements

None.

### Content

| Page               | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| [[attributes \| debug.h : attributes]] | Defines a set of C++ attributes as preprocessor macros in order to be compatible accross compilers and language versions. |
| [[debug \| debug.h : debug]] | Defines the namespace ```debug``` and provides utility functions for I/O manipulation. |
| [[diagnostic \| debug.h : diagnostic]] | Executes pragma directives to enable compiler diagnostics.                  |
| [[feature test macros \| debug.h : feature test macros]] | Provides a set of preprocessor macros which detects the presence of C++ standards and experimental features. |
| [[keywords \| debug.h : keywords]] | Defines a set of C++ keywords as preprocessor macros in order to be compatible with older language versions. |
