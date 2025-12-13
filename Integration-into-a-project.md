### Static adding to a project as a submodule or subfolder:
Integration as a submodule:
```
git submodule add https://github.com/artemvlas/qmicroz <path-to-submodule>
```
add the _qmicroz subdir_ to the main project's _CMakeLists.txt_ file:
```
set(BUILD_TESTS OFF)
set(INSTALL_FILES OFF)
add_subdirectory(qmicroz)
```
And link the library:
```
target_link_libraries(${PROJECT_NAME} PRIVATE qmicroz)
```
And then in your *.cpp file:
```
#include "qmicroz.h"

QMicroz::extract("zip_file_path");
```
[Example](https://github.com/artemvlas/veretino/tree/main/submodules)

### How to link a shared library to an existing project:
Trivial example. Windows system, you have ready-made files: _qmicroz.h_ and _libqmicroz.dll_\
Just create a folder in the root of your Qt project (for example **'lib'**) and copy these files into it.

And add to CMakeLists.txt:
```
include_directories("lib")
link_directories("lib")

target_link_libraries(${PROJECT_NAME} PRIVATE qmicroz)
```