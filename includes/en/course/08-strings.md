## 8. Strings

A C string is a `char` array terminated by `\0`. Capacity must include the terminator.
```c
char name[16] = "Ada";
```
`strlen` counts bytes before `\0` (not Unicode characters in UTF-8); `strcmp` compares lexicographically; `strcpy` copies but requires a large enough destination; `strcat` also requires enough capacity. Prefer size-controlled operations and check input results.

Read a line:
```c
char line[128];
if (fgets(line, sizeof line, stdin) != NULL) { /* process */ }
```
`fgets` may keep `\n`; a line may be truncated if the buffer is too small. In-place string algorithms can use read/write pointers, with the write position never ahead of the read position.

Removing a kept `\n` requires checking what was actually read:

```c
#include <string.h>

char line[128];
if (fgets(line, sizeof line, stdin) != NULL) {
    size_t len = strlen(line);
    if (len > 0 && line[len - 1] == '\n') line[len - 1] = '\0';
    else if (len == sizeof line - 1 && line[len - 1] != '\n') {
        /* line too long: the rest remains in the stream. */
    }
}
```

> **See also**: [Cheat sheet — Arrays and strings](cheat-sheets/03-arrays-strings.md) · [Exercises — sheet 2](../exercises/sheets/02_Functions.md).
