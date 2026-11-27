# Cheat sheet — Pointers and memory

Covers chapters 7 and 9 of the [detailed course](../index.md).<br>
Headers: `<stdlib.h>`, `<stddef.h>`, `<stdint.h>` for `SIZE_MAX`.

## Essential syntax

| Syntax | Purpose |
|---|---|
| `int *p = &x;` | address of `x` |
| `*p = 3;` | dereference |
| `p + i` | pointer arithmetic |
| `int *p = malloc(n * sizeof *p);` | allocation |
| `free(p);` | release |
| `realloc(p, new_size)` | resize |

## Rules to remember

- Never dereference an uninitialised pointer.
- Check `malloc` against `NULL`.
- Free each allocation exactly once.
- For `realloc`: temporary pointer, zero size and overflow handled separately.

## Minimal example

```c
/* a is NULL or owns a block; new_n is size_t. */
if (new_n == 0) {
    free(a);
    a = NULL;
} else if (new_n > SIZE_MAX / sizeof *a) {
    /* overflow: a unchanged */
} else {
    int *tmp = realloc(a, new_n * sizeof *a);
    if (tmp != NULL) a = tmp;
}
/* update sizes only after success */
```

## Quick diagnostics

| Symptom | Likely cause | Check |
|---|---|---|
| Crash on `*p` | `p` is uninitialised or `NULL` | initialise with `&x` or `malloc`, then test |
| Double free | pointer left dangling after `free` | `free(p); p = NULL;` |
| Old block lost after `realloc` | direct assignment to `p` | use `tmp`, then check before replacing |
| Write corrupts random memory | unchecked `malloc` | test `p != NULL` before writing |

## Common mistakes

!!! warning "`p = realloc(p, n);`"
    old block lost on failure.
    Fix: use `tmp`

!!! warning "`free(p); free(p);`"
    double free.
    Fix: set `p = NULL` after `free`

!!! warning "`*p` when `p == NULL`"
    undefined behaviour.
    Fix: test `p != NULL`

## See also

- [Sheet 3 — Pointers](../../exercises/sheets/03_Pointers.md)
- [Glossary — malloc / realloc / NULL](../../glossary/index.md)
