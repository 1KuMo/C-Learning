## 2. Conditions and loops

```c
if (x < 0) { /* ... */ }
else if (x == 0) { /* ... */ }
else { /* ... */ }
```
`switch` suits discrete choices; each `case` typically ends with `break`.

```c
for (int i = 0; i < n; ++i) { /* known repetition */ }
while (condition) { /* repeat while true */ }
do { /* runs at least once */ } while (condition);
```
`break` exits the current loop or switch; `continue` moves to the next iteration. Check termination conditions to avoid infinite loops.

[Exercise sheet — Variables, conditions, and loops](../exercises/sheets/01_Variables_IF_Loops.md)

> **See also**: [Cheat sheet — Conditions and loops](cheat-sheets/02-control-flow.md).
