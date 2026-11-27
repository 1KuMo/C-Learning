# Cheat sheet — Functions and recursion

Covers chapters 5-6 of the [detailed course](../index.md).  
Headers: `<stddef.h>` for `size_t`.

## Essential syntax

| Syntax | Purpose |
|---|---|
| `int f(int x);` | prototype |
| `return value;` | single return value |
| `void minmax(const int t[], size_t n, int *min, int *max);` | output parameters |
| `if (n == 0) return 0;` | base case |
| `static int counter;` | static-lifetime variable |

## Rules to remember

- Simple arguments are passed by value.
- C cannot return arrays by value: write into an output array.
- Recursion needs a base case and progress towards it.
- `0!` to `20!` fit in a 64-bit `unsigned long long`.

## Minimal example

```c
void minmax(const int t[], size_t n, int *min, int *max) {
    if (n == 0) return;
    *min = *max = t[0];
    for (size_t i = 1; i < n; i++) {
        if (t[i] < *min) *min = t[i];
        if (t[i] > *max) *max = t[i];
    }
}
```

## Common mistakes

!!! warning "No base case"
    stack overflow.
    Fix: add `if (n == 0) return ...;`

!!! warning "`return &local;`"
    address dies at return.
    Fix: allocate or pass a pointer

!!! warning "naive recursive Fibonacci"
    exponential cost.
    Fix: iterative version

## See also

- [Sheet 2 — Functions](../../exercises/sheets/02_Functions.md)
- [Glossary — static](../../glossary/index.md)
