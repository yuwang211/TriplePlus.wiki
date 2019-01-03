Use follow code to open debug mode.

```c++
#define TPL_DEBUG
```

This part contains following functions.

* Assert(exp, msg)

    If not exp, output msg and exit the program.

* Warning(exp, msg)

    If not exp, output msg but not exit the program.

* Debug(exp)

    Just execute exp.