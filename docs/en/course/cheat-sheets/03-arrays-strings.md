# Cheat sheet — Arrays and strings

Covers chapters 4 and 8 of the [detailed course](../index.md).<br>
Headers: `<string.h>` for string functions.

## Essential syntax

| Syntax | Purpose |
|---|---|
| `int t[5];` | array of 5 integers |
| `int m[2][3];` | 2 × 3 matrix |
| `t[i]` | access index `i` |
| `char s[16] = "Ada";` | string with capacity 16 |
| `strlen(s)` | bytes before `\0` |
| `strcmp(a, b)` | lexicographic comparison |
| `strcpy(dst, src)` | copy if `dst` is large enough |

## Rules to remember

- String capacity includes the final `\0`.
- Arrays often decay to pointers when passed to functions.
- `strlen` counts bytes, not UTF-8 characters.
- Check bounds before every access.

## Minimal example

```c
char dst[16];
if (strlen(src) < sizeof dst) {
    strcpy(dst, src);
}
```

## Quick diagnostics

| Symptom | Likely cause | Check |
|---|---|---|
| Crash on `t[n]` | the last index is `n - 1` | check the bound before accessing |
| `strcmp` is always false | `==` compares addresses | use `strcmp(a, b) == 0` |
| Truncated string or visible `
` | `fgets` keeps the newline | check `strlen` and remove `
` |
| Surprising `sizeof t` inside a function | the array decayed to a pointer | pass `n` separately |

## Common mistakes

!!! warning "`t[n]` on an array of `n`"
    out of range.
    Fix: `t[n - 1]`

!!! warning "`if (s == "Ada")`"
    compares addresses.
    Fix: `strcmp(s, "Ada") == 0`

!!! warning "`char s[3] = "Ada";`"
    string too long for the array: compile-time error.
    Fix: `char s[4]`

## See also

- [Sheet 1 — ex. 19-20](../../exercises/sheets/01_Variables_IF_Loops.md)
- [Sheet 2 — ex. 15-17](../../exercises/sheets/02_Functions.md)
- [Glossary](../../glossary/index.md)
