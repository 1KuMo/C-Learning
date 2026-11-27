## 0. Programming and compiling

A typical workflow: understand the problem, define inputs and outputs, choose an algorithm, write code, compile, test, and debug.

```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -g main.c -o main
./main
```
- `-std=c11`: use C11 for broad compatibility; `-std=c23` is also appropriate on a C23-capable compiler.
- `-Wall -Wextra -Wpedantic`: enable useful warnings.
- `-g`: debugging information.
- If the program uses `<math.h>` (for example `sqrt`), add `-lm` after the output name: `gcc ... main.c -o main -lm`.

The first example is a complete program. Later examples are snippets: add the relevant headers (`<stdio.h>`, `<stdlib.h>`, `<stddef.h>`, `<stdint.h>`, `<string.h>`, `<limits.h>`, `<ctype.h>`, `<math.h>`) and place statements inside a function.

A minimal program:
```c
#include <stdio.h>
int main(void) {
    printf("Hello, world!\n");
    return 0;
}
```

> **See also**: [Cheat sheet — Basics and types](cheat-sheets/01-basics.md) · [Exercises — sheet 1](../exercises/sheets/01_Variables_IF_Loops.md).
