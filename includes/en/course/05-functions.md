## 5. Functions and procedures

A function encapsulates a task and has a return type. A `void` function returns no value. Prototypes declare a signature before use.
```c
int max3(int a, int b, int c);
int max3(int a, int b, int c) {
    int m = (a > b) ? a : b;
    return (m > c) ? m : c;
}
```
Arguments are passed by value: changing a simple parameter does not change the caller's variable. To modify the caller's variable, pass a pointer. Local variables are scoped to their block. Avoid globals for ordinary program state.

For example, in `max3(2, 7, 5)`, `m` is first `7`, then the function returns `7`. Each call owns its parameters and local variables.

```c
void swap_wrong(int a, int b) {
    int tmp = a;
    a = b;
    b = tmp;
}
```

This function only swaps two copies: the caller’s `x` and `y` do not change. The correct pointer version appears in chapter 7.

### Multiple outputs
C returns one value directly. To produce multiple results, use output pointer parameters, return a structure, or write into an output array (C cannot return arrays by value).
```c
void minmax(const int a[], size_t n, int *min, int *max);
```
Check preconditions (for example, `n > 0` and valid pointers).

[Exercise sheet — Functions](../exercises/sheets/02_Functions.md)

> **See also**: [Cheat sheet — Functions and recursion](cheat-sheets/04-functions-recursion.md).
