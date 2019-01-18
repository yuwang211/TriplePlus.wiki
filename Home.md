Welcome to the TriplePlus wiki!

TriplePlus library (shortened as tplib) is an extended lib for C++.

### How to use it?
tplib consists of several components, you can include all of them or just some of them. For example, if you want to include the component bitmap, put following code in your code:

```c++
#define TPIMPORT_BITMAP
#include "tplib/tplib.h"
```

All variables, functions and classes of tplib are in the namespace tplib. Putting following code to use them directly (not recommended).

```c++
using namespace tplib;
```

### Components of tplib
* [default](https://github.com/yuwang211/TriplePlus/wiki/default)
* data structure
    + map
    + deque
* math
    + [matrix](https://github.com/yuwang211/TriplePlus/wiki/matrix)
    + signal
* file
    + bitmap