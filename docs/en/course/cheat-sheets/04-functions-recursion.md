# Cheat sheet — Functions and recursion

Covers chapters 5-6 of the [detailed course](../index.md).<br>
Headers: `<stddef.h>` for `size_t`.

## Essential syntax

| Syntax | Purpose |
|---|---|
| `int f(int x);` | prototype |
| `return value;` | single return value |
| `void minmax(const int t[], size_t n, int *min, int *max);` | output parameters |
| `if (n <= 1) return 1;` | base case of factorial |
| `return n * fact(n - 1);` | smaller call + pending operation |
| `static int counter;` | static-lifetime variable |

## Rules to remember

- Write the contract in one sentence before the code.
- Valid recursion has a **reachable base case** and a **strictly decreasing measure**.
- The pending operation runs on return, not during descent: `fact(3)` descends `3 → 2 → 1`, then returns `1 → 2 → 6`.
- Simple arguments are passed by value: `swap_wrong(int a, int b)` does not swap the caller's variables.
- An array passed to a function becomes a pointer: also pass its length as `size_t n`.
- Never return the address of a local variable.
- `0!` to `20!` fit in a 64-bit `unsigned long long`.

## Minimal example

```c
/* fact(n) returns n! for 0 <= n <= 20. */
unsigned long long fact(unsigned n) {
    if (n <= 1) return 1;              /* base case */
    return n * fact(n - 1);            /* n decreases; multiplication pending */
}
```

## Quick diagnostics

| Symptom | Likely cause | Check |
|---|---|---|
| stack overflow | no base case or non-decreasing measure | `if (n <= 1) return 1;` then `fact(n - 1)` |
| every `n > 1` gives `1` | recursive call without `return` | `return n * fact(n - 1);` |
| `fact(0)` gives a huge value | test `n != 1` followed by `n - 1` on `0` | test `n <= 1` **before** subtracting |
| `fib(n)` becomes very slow | subproblems are recomputed | iterative version or memoisation |

## Common mistakes

!!! warning "No base case"
    Incorrect: `return fact(n);`<br>
    Why: `n` never decreases, so the call stack fills up.<br>
    Fix: `return n * fact(n - 1);` after `if (n <= 1) return 1;`

!!! warning "Missing `return` on the call"
    Incorrect: `fact(n - 1); return 1;`<br>
    Why: the computed value is discarded; every `n > 1` gives `1`.<br>
    Fix: `return n * fact(n - 1);`

!!! warning "Base test too late"
    Incorrect: `if (n != 1) return n * fact(n - 1);` with `n == 0`<br>
    Why: `n - 1` becomes `UINT_MAX` for an unsigned type.<br>
    Fix: test `n <= 1` before any subtraction.

!!! warning "Naive recursive Fibonacci"
    Incorrect: `return fib(n - 1) + fib(n - 2);` with no further care<br>
    Why: the same subproblems are recomputed; exponential cost.<br>
    Fix: the iterative version from sheet 1, or memoisation.

!!! warning "`return &local;`"
    Incorrect: returning the address of a local variable.<br>
    Why: the address becomes invalid after the function returns.<br>
    Fix: allocate a block or pass in a pointer supplied by the caller.

## See also

- [Course — §6.9 Debugging routine](../index.md#69-common-mistakes-and-a-debugging-routine)
- [Sheet 2 — Preparation and exercises 5-8](../../exercises/sheets/02_Functions.md)
- [Sheet 6 — exercise 8, merge sort](../../exercises/sheets/06_Sort-Search-Lists.md)
- [Glossary — base case / call stack](../../glossary/index.md)
