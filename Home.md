Welcome to the TriplePlus wiki!

TriplePlus library (shortened as tplib) is a universal lib of C++.

### How to use it?
tplib consists of several components, you can include all of them or just some of them. For example, if you want to include the component bitmap, put following code in your code:

```c++
#define TPIMPORT_BITMAP
#include "TriplePlus/tplib.h"
```

All variables, functions and classes of tplib are in the namespace tplib.

### Components of tplib
* default
* data structure
    + map
    + deque
* math
    + matrix
    + signal
* file
    + bitmap