# Cheat sheet — Files and common errors

Covers chapter 14 and the appendices of the [detailed course](../index.md).<br>
Headers: `<stdio.h>` for streams and `FILE`.

## Essential syntax

| Syntax | Purpose |
|---|---|
| `FILE *f = fopen("in.txt", "r");` | read text |
| `fopen("out.txt", "w")` | truncate or create |
| `fopen("log.txt", "a")` | append |
| `fgets(line, sizeof line, f)` | read a line |
| `fprintf(f, "%d\n", x)` | formatted write |
| `fread` / `fwrite` | binary |
| `fclose(f)` | mandatory close |

## Rules to remember

- Always check the result of `fopen`.
- Close on every exit path.
- Use `"rb"` / `"wb"` for binary data.
- `feof` becomes true only after a failed read.

## Minimal example

```c
FILE *f = fopen("in.txt", "r");
if (f == NULL) return 1;
char line[256];
while (fgets(line, sizeof line, f) != NULL) {
    fputs(line, stdout);
}
fclose(f);
```

## Quick diagnostics

| Symptom | Likely cause | Check |
|---|---|---|
| Last line processed twice or empty line | `while (!feof(f))` | test the return value of `fgets` |
| Crash right after `fopen` | unchecked `NULL` | test `f != NULL` before use |
| Bytes changed on Windows | text mode converts CRLF | use `"rb"` / `"wb"` |
| Partial write ignored | unchecked `fprintf` / `fwrite` return value | check the return value and `ferror` |

## Common mistakes

!!! warning "`while (!feof(f))`"
    processes a failed read.
    Fix: `while (fgets(...) != NULL)`

!!! warning "`fopen` without a check"
    dereferencing `NULL`.
    Fix: test before use

!!! warning "text mode on Windows when raw bytes are wanted"
    CRLF conversion.
    Fix: mode `"rb"`

## See also

- [Sheet 5 — Files](../../exercises/sheets/05_Files.md)
- [Appendix — checklists](../appendix/index.md)
