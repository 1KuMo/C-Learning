# Cheat sheet — Basics and types

Covers chapters 0-1 of the [detailed course](../index.md).<br>
Headers: `<stdio.h>` for `printf` and `scanf`.

## Essential syntax

| Syntax | Purpose |
|---|---|
| `int x = 5;` | declaration and initialisation |
| `double m = 1.5;` | floating-point value |
| `char c = 'A';` | character / byte |
| `printf("%d\n", x);` | formatted output |
| `scanf("%d", &x);` | input: the address is required |
| `gcc -std=c11 -Wall -Wextra -Wpedantic -g main.c -o main` | compile with warnings |

## Rules to remember

- Initialise variables before reading them.
- `5 / 2` is `2` in integer arithmetic.
- `sizeof` gives a size in bytes.
- Fix every compiler warning.

## Minimal example

```c
#include <stdio.h>

int main(void) {
    int a, b;
    if (scanf("%d %d", &a, &b) != 2) return 1;
    printf("sum = %d\n", a + b);
    return 0;
}
```

## Quick diagnostics

| Symptom | Likely cause | Check |
|---|---|---|
| Result changes at every run | variable read before initialisation | assign a value before reading |
| `scanf` fails or corrupts memory | missing `&` | check the return value and pass `&x` |
| Average printed as an integer | integer division before conversion | `5.0 / 2` or an explicit cast |
| Compiler warning | format or execution path mismatch | fix it before running the program |

## Common mistakes

!!! warning "`if (x = 3)`"
    assigns instead of comparing.
    Fix: `if (x == 3)`

!!! warning "`scanf("%d", x)`"
    writes to an invalid address.
    Fix: `scanf("%d", &x)`

!!! warning "`double m = 5 / 2;`"
    integer division first.
    Fix: `5.0 / 2`

## See also

- [Sheet 1 — Variables and loops](../../exercises/sheets/01_Variables_IF_Loops.md)
- [Glossary](../../glossary/index.md)
