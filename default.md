This part are in tplib by default.

### Including following standard library:
* cstdio
* cstring
* cmath
* cstdlib
* ctime
* cstdarg
* iostream
* string
* algorithm

### Debug tools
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

### Constant
double PI

### Type
* CHAR : 8 bit integer
* BYTE : 8 bit unsigned integer
* SHORTINT : 16 bit integer
* WORD : 16 bit unsigned integer
* DWORD : 32 bit unsigned integer
* LWORD : 64 bit unsigned integer
* INT64 : 64 bit integer
* PCHAR : pointer to CHAR
* PBYTE : pointer to BYTE
* PINT : pointer to int
* PVOID : pointer

### Function
* Swap(x, y) : swap x and y
* Max(x, y) : maximum of x and y
* Min(x, y) : minimum of x and y
* Abs(x) : absolute value of x
* Sgn(x) : sign of x
* Sqr(x) : square of x
* Rand() : a random double in [0, 1)

### Class
* [Pair](https://github.com/yuwang211/TriplePlus/wiki/default:pair)
* [Bit](https://github.com/yuwang211/TriplePlus/wiki/default:bit)
* [Complex](https://github.com/yuwang211/TriplePlus/wiki/default:complex)
* [Usecnt](https://github.com/yuwang211/TriplePlus/wiki/default:usecnt)
* [Block](https://github.com/yuwang211/TriplePlus/wiki/default:block)