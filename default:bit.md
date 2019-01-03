Bit is a static class to process bits. This class is not need to be instantiated.

### Static member function

* lowbit(int x)

    return the lowest bit 1 of x

* int countOne(int x)

    return the count of bit 1 of x

* int inverse(int x)

    return the inversion of x

* int inverse(int x, int len)

    return the inversion of lowest len bits of x

* bool isOneBit(int x)
   
    return whether x contains only one bit 1

* int position(int x)

    return the position of the bit 1 of x, x satisfies isOneBit(x)==true