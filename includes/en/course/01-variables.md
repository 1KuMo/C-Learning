## 1. Variables, types, and expressions

A variable has a type, name, value, and lifetime. Common C types include `char`, `int`, `long`, `float`, `double`, and derived types. Use `sizeof(type)` to get its byte size (platform-dependent).

```c
int age = 18;
double average = 14.25;
char letter = 'A';
```

### Input and output

`printf` prints; `scanf` reads and must receive addresses for variables it fills.
```c
int n;
if (scanf("%d", &n) != 1) {
    fprintf(stderr, "Invalid input\n");
    return 1;
}
printf("n = %d\n", n);
```
Common formats: `%d` / `%i` int, `%u` unsigned, `%ld` long, `%f` float/double with `printf`, `%f` float with `scanf`, `%lf` double with `scanf`, `%c` character, `%s` string, `%zu` for `size_t`. `size_t` is the unsigned type for sizes and indices, defined in `<stddef.h>`. Never mismatch a format specifier and its argument type.

### Operators
- Arithmetic: `+ - * / %` (`%` is for integers).
- Comparison: `== != < <= > >=` (comparison yields 0 or 1).
- Logical: `&& || !` (short-circuit evaluation).
- Assignment: `=`, `+=`, `-=`, `*=`, `/=`.
- Increment: `++i`, `i++` (expression values differ in some contexts).
- Cast: `int x = (int)3.8;` truncates toward zero.

Integer division: `7 / 2` is `3`; `7.0 / 2` is `3.5`. Avoid integer overflow and division by zero. Use parentheses when precedence is unclear.

!!! warning "Common mistake — `=` vs `==`"
    `if (x = 3)` assigns 3 and then tests the value; use `if (x == 3)` to compare.
    `scanf("%d", x)` (without `&`) writes to an invalid address; the correct form is `scanf("%d", &x)`.

> **See also**: [Cheat sheet — Basics and types](cheat-sheets/01-basics.md) · [Exercises — sheet 1](../exercises/sheets/01_Variables_IF_Loops.md).
