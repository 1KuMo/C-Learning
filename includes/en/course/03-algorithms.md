## 3. Elementary algorithms

### Accumulate and count
```c
int sum = 0;
int count = 0;
for (int i = 1; i <= n; ++i) { sum += i; ++count; }
```

The loop invariant is: before iteration `i`, `sum` holds `1 + ... + (i-1)` and `count` is `i - 1`. After the iteration, they hold the sum up to `i` and `i`. Checking this invariant explains why initialising to `0` and using `i <= n` are correct.

### Minimum, maximum, and average
For a non-empty array, initialize min and max from its first element, then scan the remainder. Compute the average using an appropriate sum type and floating-point division: `(double)sum / n`. Do not assume an `int` sum can never overflow.

### Swap two values
```c
void swap_int(int *a, int *b) {
    int tmp = *a;
    *a = *b;
    *b = tmp;
}
```

Here `int *a` is a pointer parameter and `*a` is the pointed-to value; details come in [chapter 7](#7-pointers-and-addresses).

### Integer digits
The last digit of a positive integer is `n % 10`; remove it using `n /= 10`. Handle zero and negative numbers, especially `INT_MIN`, which cannot simply be negated in an `int`.

> **See also**: [Cheat sheet — Conditions and loops](cheat-sheets/02-control-flow.md) · [Exercises — sheet 1](../exercises/sheets/01_Variables_IF_Loops.md).
