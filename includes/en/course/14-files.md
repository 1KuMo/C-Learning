## 14. Files

Standard streams: `stdin`, `stdout`, `stderr`. Files use `FILE *` and `fopen`.
```c
FILE *f = fopen("data.txt", "r");
if (f == NULL) { perror("data.txt"); return 1; }
char line[256];
while (fgets(line, sizeof line, f) != NULL) {
    fputs(line, stdout);
}
if (ferror(f)) { perror("read"); }
if (fclose(f) != 0) { /* handle error */ }
```

The loop tests the result of the read, not `feof` before reading. `feof(f)` becomes true only after a failed read; `ferror(f)` distinguishes a real error from normal end-of-file.
Modes: `r` read, `w` write/truncate, `a` append; add `b` for binary (`rb`, `wb`, etc.); `+` enables reading/writing. Check open, read, write, and close operations.
- Text: `fgets`, `fprintf`, `fputs`, `fgetc`.
- Binary: `fread`, `fwrite`; these transfer bytes, not a universally portable struct format (padding, endianness, type sizes).
- Copy: read with a buffer, then write.
- Simple CSV: parse a line and convert with error checks; real CSV can contain quoted fields and escaped delimiters, so plain `strtok` is insufficient.
- `fseek`, `ftell`: reposition and query position, subject to file type and mode.
- Errors: check `ferror`, use `feof` correctly, and inspect function return values.

[Exercise sheet — Files](../exercises/sheets/05_Files.md)

!!! warning "Common mistake — `feof`"
    `while (!feof(f))` processes a failed read. Use `while (fgets(line, sizeof line, f) != NULL)` and check the result of `fopen`.

> **See also**: [Cheat sheet — Files and common errors](cheat-sheets/08-files-errors.md).
