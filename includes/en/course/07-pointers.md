## 7. Pointers and addresses

A pointer stores an object address (or `NULL`). `&x` gives the address of `x`; `*p` accesses the pointed-to object.
```c
int x = 42;
int *p = &x;
*p = 50; // x becomes 50
```

Simplified picture:

```text
x: [ 50 ]      p: [ address of x ]
       ^                    |
       +---- *p ------------+
```

`&x` gives the address of the cell `x`; `*p` designates that same cell. The two operations are inverses.

!!! warning "Common mistake — uninitialised pointer"
    `int *p; *p = 3;` writes to an arbitrary address: undefined behaviour.
    Fix: initialise `p` with `&x`, `malloc`, or `NULL`, then check before dereferencing.

Only dereference valid, properly aligned pointers to live objects. `NULL` is a sentinel, not a usable address. `%p` prints an address; pass `(void *)p`.

### Pointer arithmetic
If `p` points to an array element, `p + 1` refers to the next element. Arithmetic is only valid within the array or one past its end (without dereferencing that one-past position). `a[i]` is equivalent to `*(a + i)`.
```c
const int *p = a;
for (size_t i = 0; i < n; ++i, ++p) { /* read *p */ }
```

### `const` and pointers
- `const int *p`: cannot modify the int through `p`.
- `int *const p`: the pointer value stored in `p` cannot change.
- `const int *const p`: neither the pointer nor the pointed value can be changed through this name.

[Exercise sheet — Pointers](../exercises/sheets/03_Pointers.md)

> **See also**: [Cheat sheet — Pointers and memory](cheat-sheets/05-pointers-memory.md).
