## 4. Arrays

A static array contains elements of the same type stored contiguously. Indices range from `0` to `n-1`.
```c
int values[5] = {4, 8, 1, 6, 3};
for (size_t i = 0; i < 5; ++i) printf("%d\n", values[i]);
```
C does not automatically check bounds. Accessing outside the array is undefined behavior. A function receiving an array should also receive its length:
```c
void print_array(const int a[], size_t n);
```

### Passing an array to a function

In `void print_array(const int a[], size_t n)`, parameter `a` is adjusted to a pointer to the first element: the caller’s array length is not passed with it. Therefore `sizeof a` inside `print_array` gives the size of a pointer, not `n * sizeof(int)`. The length must always be a separate parameter.

```c
void print_array(const int a[], size_t n) {
    /* a points to a[0]; n is the only source of the length. */
    for (size_t i = 0; i < n; ++i) printf("%d\n", a[i]);
}
```

### Multidimensional arrays
```c
int matrix[2][3] = {{1,2,3},{4,5,6}};
```
Loop over rows, then columns. C arrays are stored row-major. A square matrix flattened into a 1D array of dimension `N` stores element `(i,j)` at `a[i * N + j]`.

!!! warning "Common mistake — out-of-bounds index"
    An array of `n` items runs from `t[0]` to `t[n - 1]`. `t[n]` is out of bounds; the loop must use `i < n`.

> **See also**: [Cheat sheet — Arrays and strings](cheat-sheets/03-arrays-strings.md) · [Exercises — sheet 1](../exercises/sheets/01_Variables_IF_Loops.md).
