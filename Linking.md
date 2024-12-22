### How to link a compiled library to an existing project:
Trivial example. Windows system, you have ready-made files: _qmicroz.h_ and _libqmicroz.dll_\
Just create a folder in the root of your Qt project (for example **'lib'**) and copy these files into it.

And add to CMakeLists.txt:
```
include_directories("lib")
link_directories("lib")

target_link_libraries(${PROJECT_NAME} PRIVATE qmicroz)
```
And then in your *.cpp file:
```
#include "qmicroz.h"
```