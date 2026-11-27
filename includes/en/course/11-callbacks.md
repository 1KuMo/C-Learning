## 11. Library functions, callbacks, and `qsort`

A function can receive a pointer to another function (callback). Typical signature:
```c
int apply_one(int value, int (*f)(int));
```
`qsort` from `<stdlib.h>` takes a comparator:
```c
int compare_ints(const void *a, const void *b) {
    int x = *(const int *)a;
    int y = *(const int *)b;
    return (x > y) - (x < y); // avoids x-y overflow
}
```
The comparator returns a negative value, zero, or positive. Do not return `x-y` for extreme values. Implement descending order without overflow.

Complete call:

```c
#include <stdlib.h>

int values[] = {5, -2, 9, 0};
size_t n = sizeof values / sizeof values[0];
qsort(values, n, sizeof values[0], compare_ints);
/* values now contains -2, 0, 5, 9. */
```

The four arguments are: address of the first element, element count, size of one element, then the comparator. The comparator must be consistent: if `cmp(a,b) < 0`, then `cmp(b,a) > 0`.

[Exercise sheet — Callbacks and qsort](../exercises/sheets/03_Pointers.md)

!!! warning "Common mistake — `qsort` comparator"
    After casting and dereferencing, do not return `x - y`: the result can overflow. Use `(x > y) - (x < y)`.

> **See also**: [Cheat sheet — Structures and callbacks](cheat-sheets/06-structs-callbacks.md).
