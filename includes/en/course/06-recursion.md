## 6. Recursion

A recursive function calls itself. It is not a disguised loop: it solves a problem by handing a **smaller instance of the same problem** to itself, then combines the result.

Before writing code, ask three questions:

1. What is the **base case**, the smallest instance that can be solved directly?
2. What smaller call is made?
3. What operation or value remains after that call returns?

### 6.1 The recursive idea

Start with an example that returns no value, so the self-call is visible on its own:

```c
#include <stdio.h>

void countdown(unsigned n) {
    if (n == 0) return;       /* base case */
    printf("%u ", n);
    countdown(n - 1);          /* smaller problem */
}
```

`countdown(3)` prints `3 2 1 `. Execution does not stay in one frame: each call owns its own `n`. The current call waits for the next call to finish before continuing.

**Contract of `countdown(n)`**: print the integers from `n` down to `1`, or print nothing when `n == 0`.

### 6.2 Base cases and boundary values

A base case must be **reachable** from every valid call. It can be single or multiple:

- factorial: `n == 0` or `n == 1` directly return `1`;
- Fibonacci: `n == 0` returns `0` and `n == 1` returns `1`;
- empty interval: `n == 0` or `lo >= hi` returns `0` or “not found”.

```c
unsigned long long factorial(unsigned n) {
    if (n <= 1) return 1;              /* base case */
    return n * factorial(n - 1);       /* smaller call + combination */
}
```

With a 64-bit `unsigned long long`, only `0!` through `20!` fit. Beyond that the result is wrong because of overflow: reject the input or use a larger representation.

### 6.3 Progress and termination

You must always be able to name a **measure that strictly decreases** from one call to the next. It is that measure, not merely the presence of an `if`, that guarantees termination.

| Function | Recursive call | Decreasing measure |
|---|---|---|
| `factorial(n)` | `factorial(n - 1)` | `n` |
| `gcd(a, b)` | `gcd(b, a % b)` | `b`, because `a % b < b` |
| `pow_int(a, n)` | `pow_int(a, n / 2)` | `n/2` |
| `sum_prefix(a, n)` | `sum_prefix(a, n - 1)` | `n` |
| search on `[lo, hi)` | `[lo, mid)` or `[mid+1, hi)` | `hi - lo` |

!!! warning "Common mistake — no progress"
    ```c
    unsigned long long fact(unsigned n) {
        if (n <= 1) return 1;
        return fact(n);          /* n never decreases */
    }
    ```
    The base case exists but is never reached: the call stack grows until it overflows.
    Fix: `return n * fact(n - 1);`.

### 6.4 Call stack, descent and return

Each call reserves a frame on the **call stack**: its parameters, local variable and return address. Trace `factorial(4)`.

**Descent:**

| Depth | Call | `n` | Pending operation |
|---:|---|---:|---|
| 1 | `factorial(4)` | 4 | `4 * factorial(3)` |
| 2 | `factorial(3)` | 3 | `3 * factorial(2)` |
| 3 | `factorial(2)` | 2 | `2 * factorial(1)` |
| 4 | `factorial(1)` | 1 | no call, return `1` |

**Return:**

```text
factorial(2) = 2 * 1 = 2
factorial(3) = 3 * 2 = 6
factorial(4) = 4 * 6 = 24
```

The last call is the first to return a value: this is LIFO (*last in, first out*). The pending operation runs during the return phase, not during descent.

Excessive depth exhausts the stack. In C, do not assume the compiler will automatically turn tail recursion into a loop.

### 6.5 Return values and combination

The value computed by one call can be combined in three ways:

- **one multiplication with one call**: `n * factorial(n - 1)`;
- **two independent calls**: `fib(n - 1) + fib(n - 2)`;
- **divide, solve, merge**: merge sort, covered later.

```c
unsigned long long fib(unsigned n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```

Each level creates two calls. `fib(5)` is not just “five steps”: it recomputes the same subproblems many times. The result is correct, but the cost is exponential. The iterative version in [sheet 1](../exercises/sheets/01_Variables_IF_Loops.md) is preferable when performance matters.

### 6.6 Recursion with several parameters

Several parameters do not change the method: identify which ones carry progress, and check the invariants.

```c
unsigned gcd(unsigned a, unsigned b) {
    if (b == 0) return a;
    return gcd(b, a % b);
}
```

`gcd(12, 8)` gives `gcd(8, 4)`, then `gcd(4, 0)`, then `4`. The decreasing measure is `b`: the remainder `a % b` is always strictly smaller than `b`.

Fast exponentiation shows a deferred combination:

```c
unsigned long long pow_int(unsigned long long a, unsigned n) {
    if (n == 0) return 1;
    if (n % 2 == 0) {
        unsigned long long h = pow_int(a, n / 2);
        return h * h;                  /* combine after the return */
    }
    return a * pow_int(a, n - 1);
}
```

When `n` is even, there is no second call: compute `a^(n/2)` once, then square it.

### 6.7 Recursion on arrays and intervals

Arrays were introduced in chapter 4. A prefix sum avoids pointer arithmetic and shows how to pass the length:

```c
#include <stddef.h>

unsigned long long sum_prefix(const int a[], size_t n) {
    if (n == 0) return 0;              /* empty array */
    return (unsigned long long)a[n - 1] + sum_prefix(a, n - 1);
}
```

`sum_prefix(a, 3)` handles `a[2]`, then `a[1]`, then `a[0]`. The decreasing measure is `n`.

A search over a half-open interval `[lo, hi)` uses two bounds:

```c
#include <stddef.h>

int find_rec(const int a[], size_t lo, size_t hi, int x) {
    if (lo >= hi) return 0;            /* empty interval */
    size_t mid = lo + (hi - lo) / 2;
    if (a[mid] == x) return 1;
    if (a[mid] < x) return find_rec(a, mid + 1, hi, x);
    return find_rec(a, lo, mid, x);
}
```

The invariant is “the part still to examine is exactly `[lo, hi)`”. Each call shrinks that part. This is the model used by merge sort in [sheet 6](../exercises/sheets/06_Sort-Search-Lists.md).

### 6.8 Recursion or iteration

Both versions compute the same sum, but not in the same way:

=== "Iterative"

    ```c
    unsigned long long sum_loop(const int a[], size_t n) {
        unsigned long long s = 0;
        for (size_t i = 0; i < n; ++i) s += (unsigned long long)a[i];
        return s;
    }
    ```

=== "Recursive"

    ```c
    unsigned long long sum_prefix(const int a[], size_t n) {
        if (n == 0) return 0;
        return (unsigned long long)a[n - 1] + sum_prefix(a, n - 1);
    }
    ```

Prefer recursion when the problem structure is naturally recursive (trees, intervals that split, lists). Prefer a loop when the depth may be large or the same subproblem would be recomputed. Compare readability too: a clear recursion beats a loop with hard-to-follow state, but not the reverse.

See also [Beyond the core, §2](../beyond-core/index.md#2-recursion-call-trees-cost-and-alternatives) for cost and call trees.

### 6.9 Common mistakes and a debugging routine

| Mistake | Why it fails | Fix |
|---|---|---|
| `fact(n)` with no base case | no call ever stops | add `if (n <= 1) return 1;` |
| `return fact(n);` | the measure does not decrease | call with `n - 1`, `n/2` or a shorter interval |
| `if (n != 1) return n * fact(n - 1);` | for `n == 0`, `n - 1` becomes `UINT_MAX` | test `n <= 1` **before** subtracting |
| recursive call without `return` | computed value is discarded | explicit `return` on every path |
| naive `fib(n)` | subproblems are recomputed | iterative version or memoisation |

Practical five-step method:

1. Write the function contract in one sentence.
2. Name the base case and check that it is reachable.
3. Name the measure that strictly decreases.
4. Trace `n = 0`, `n = 1` and `n = 2` by hand, noting the pending operation.
5. Compile with `-Wall -Wextra -Wpedantic`: a path without `return` is a warning to fix, not an opinion.

!!! warning "Common mistake — missing `return`"
    ```c
    unsigned long long fact(unsigned n) {
        if (n <= 1) return 1;
        fact(n - 1);                /* value computed then ignored */
        return 1;                   /* every n > 1 gives 1 */
    }
    ```
    Fix: `return n * fact(n - 1);`.

> **See also**: [Cheat sheet — Functions and recursion](cheat-sheets/04-functions-recursion.md) · [Exercises — sheet 2, exercises 5-8 and preparation](../exercises/sheets/02_Functions.md) · [Exercises — sheet 6, merge sort](../exercises/sheets/06_Sort-Search-Lists.md).
