# Cheat sheet — Structures and callbacks

Covers chapters 10-11 of the [detailed course](../index.md).<br>
Headers: `<stdlib.h>` for `qsort`.

## Essential syntax

| Syntax | Purpose |
|---|---|
| `typedef struct { int x, y; } Point;` | type definition |
| `p.x` / `pp->x` | direct / pointer member access |
| `int cmp(const void *a, const void *b)` | comparator |
| `qsort(t, n, sizeof *t, cmp)` | generic sort |

## Rules to remember

- A comparator returns < 0, 0 or > 0.
- Cast `void *` to the element type.
- Avoid `a - b` for integers (overflow).
- Do not return the address of a local structure.

## Minimal example

```c
typedef struct { int x, y; } Point;

int cmp_x(const void *a, const void *b) {
    int xa = ((const Point *)a)->x;
    int xb = ((const Point *)b)->x;
    return (xa > xb) - (xa < xb);
}
```

## Quick diagnostics

| Symptom | Likely cause | Check |
|---|---|---|
| `qsort` does not sort or crashes | comparator does not cast `void *` | cast to `const Point *` |
| Result depends on the input data | inconsistent comparator | check `cmp(a,b) = -cmp(b,a)` and `-1/0/1` |
| `pp.x` rejected by the compiler | `pp` is a pointer | write `pp->x` |
| Wrong comparison for extreme values | `a - b` overflows | `(xa > xb) - (xa < xb)` after casting |

## Common mistakes

!!! warning "`return a - b;`"
    possible overflow.
    Fix: `(xa > xb) - (xa < xb)` after the casts

!!! warning "`pp.x` when `pp` is a pointer"
    syntax error.
    Fix: `pp->x`

!!! warning "comparator without cast"
    invalid type access.
    Fix: cast to `const Point *`

## See also

- [Sheet 4 — Structures](../../exercises/sheets/04_Functions-Structures.md)
- [Sheet 3 — callbacks and qsort](../../exercises/sheets/03_Pointers.md)
