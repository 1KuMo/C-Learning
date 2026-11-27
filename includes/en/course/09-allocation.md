## 9. Dynamic allocation

`malloc` reserves bytes; `calloc` reserves and zero-initializes; `realloc` resizes; `free` releases. Allocation functions return `NULL` on failure.
```c
size_t n = 10;
int *a = malloc(n * sizeof *a);
if (a == NULL) return 1;
/* use a */
free(a);
a = NULL;
```
Check size calculations (overflow risk), allocation success, and free each allocation exactly once. Use a temporary pointer with `realloc` so failure does not lose the old block.
```c
/* a is NULL or owns a block; new_n has type size_t. */
if (new_n == 0) {
    free(a);
    a = NULL;
} else if (new_n > SIZE_MAX / sizeof *a) {
    /* Handle size overflow; a remains unchanged. */
} else {
    int *tmp = realloc(a, new_n * sizeof *a);
    if (tmp != NULL) {
        a = tmp;
    } else {
        /* Handle allocation failure; a remains valid. */
    }
}
```
Include `<stdlib.h>` and `<stdint.h>`. Update logical size/capacity only after success. Zero-size `realloc` has undefined behavior in C23.

A dynamic 2D array can use an array of pointers (separate allocations) or one contiguous block. A contiguous block simplifies cleanup and improves locality.

Possible states of `a` after a resize attempt:

| Outcome | State of `a` |
|---|---|
| Success | new block, old block released |
| Failure (`tmp == NULL`) | old block unchanged and still valid |
| `new_n == 0` | `a` is `NULL` after release |

Ownership rule: a function that receives an allocated block must state whether it frees it or returns it to the caller. Unless stated otherwise, the caller frees the block it receives.

!!! warning "Common mistake — `realloc`"
    `p = realloc(p, n)` loses the old block if allocation fails. Use a temporary pointer, handle `n == 0`, and check overflow in `n * sizeof *p`.

> **See also**: [Cheat sheet — Pointers and memory](cheat-sheets/05-pointers-memory.md) · [Exercises — sheet 3](../exercises/sheets/03_Pointers.md).
