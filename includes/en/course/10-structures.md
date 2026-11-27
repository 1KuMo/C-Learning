## 10. Structures and `typedef`

A structure groups fields of different types.
```c
typedef struct {
    char name[32];
    double grade;
} Student;
Student s = {"Sam", 15.5};
```
Use `s.grade`; through a pointer, use `p->grade` (equivalent to `(*p).grade`). Structures can be passed by value or address. Use a pointer when modifying an object or avoiding a copy.
Common exercise structures: point, rectangle, complex number, fraction, date, time, student, book, account, statistics. Check invariants (e.g. nonzero fraction denominator, valid balances and amounts).

[Exercise sheet — Structures](../exercises/sheets/04_Functions-Structures.md)

> **See also**: [Cheat sheet — Structures and callbacks](cheat-sheets/06-structs-callbacks.md).
