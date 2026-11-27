# Cheat sheet — Lists, searching and sorting

Covers chapters 12-13 of the [detailed course](../index.md).<br>
Headers: `<stdlib.h>` for `malloc` and `free`.

## Essential syntax

| Syntax | Purpose |
|---|---|
| `struct Node { int v; struct Node *next; };` | node |
| `head = new_node;` | push front |
| `while (p != NULL) { p = p->next; }` | traversal |
| `bsearch(&x, t, n, sizeof *t, cmp)` | binary search |
| `qsort` | generic sort |

## Rules to remember

- Binary search requires a sorted array.
- Push-front changes `head`: pass a double pointer.
- Free every node.
- `O(n log n)` for merge/heap sort; `O(n²)` for simple sorts.

## Minimal example

```c
void push_front(Node **head, int v) {
    Node *n = malloc(sizeof *n);
    if (n != NULL) { n->v = v; n->next = *head; *head = n; }
}
```

## Quick diagnostics

| Symptom | Likely cause | Check |
|---|---|---|
| List stays empty after `push_front(head, v)` | `head` passed by value | `push_front(&head, v)` with `Node **head` |
| Node lost after deletion | next node not saved | keep `next` before `free` |
| Binary search gives a wrong answer | array unsorted or bound computed badly | sort first, then `lo + (hi - lo) / 2` |
| Memory leak | nodes never freed | traverse and `free` every node |

## Common mistakes

!!! warning "`push_front(head, v)` with `head` by value"
    head never updated.
    Fix: `push_front(&head, v)`

!!! warning "binary search on unsorted data"
    wrong result.
    Fix: sort first

!!! warning "Discarding a list without freeing its nodes"
    memory leak (traversal itself is correct).
    Fix: `while (head) { Node *n = head; head = head->next; free(n); }`

## See also

- [Sheet 6 — Sorting, searching, lists](../../exercises/sheets/06_Sort-Search-Lists.md)
- [Sheet 3 — ex. 17](../../exercises/sheets/03_Pointers.md)
- [Beyond the core](../../beyond-core/index.md)
