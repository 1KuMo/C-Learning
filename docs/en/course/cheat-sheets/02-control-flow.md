# Cheat sheet — Conditions and loops

Covers chapters 2-3 of the [detailed course](../index.md).  
Headers: `<stddef.h>` for `size_t`.

## Essential syntax

| Syntax | Purpose |
|---|---|
| `if (cond) { ... } else { ... }` | branch |
| `switch (x) { case 1: ...; break; }` | discrete choice |
| `while (cond) { ... }` | pre-test loop |
| `do { ... } while (cond);` | post-test loop |
| `for (int i = 0; i < n; i++)` | counted loop |
| `break` / `continue` | exit / next iteration |

## Rules to remember

- Always make a `while` condition progress.
- An array of `n` items is indexed from `0` to `n - 1`.
- Keep braces even for a single statement.
- Initialise accumulators to zero.

## Minimal example

```c
int sum = 0;
for (size_t i = 1; i <= n; i++) {
    sum += i;
}
```

## Common mistakes

!!! warning "`for (i = 0; i <= n; i++) t[i]`"
    out-of-bounds.
    Fix: `i < n`

!!! warning "`while (i < n) { s += t[i]; }`"
    `i` never changes: infinite loop.
    Fix: `i++` in the body

!!! warning "`if (n = 0)`"
    assignment instead of comparison.
    Fix: `if (n == 0)`

## See also

- [Sheet 1 — Variables and loops](../../exercises/sheets/01_Variables_IF_Loops.md)
- [Course — chapter 2](../index.md#2-conditions-and-loops)
