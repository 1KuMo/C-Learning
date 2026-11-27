# Cheat sheet — Lists, searching and sorting

Covers chapters 12-13 of the [detailed course](../index.md).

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

## Common mistakes

!!! warning "`push_front(head, v)` with `head` by value"
    head never updated.
    Fix: `push_front(&head, v)`

!!! warning "binary search on unsorted data"
    wrong result.
    Fix: sort first

!!! warning "traversal without `free`"
    memory leak.
    Fix: release each node

## See also

- [Sheet 6 — Sorting, searching, lists](../../exercises/sheets/06_Sort-Search-Lists.md)
- [Sheet 3 — ex. 17](../../exercises/sheets/03_Pointers.md)
- [Beyond the core](../../beyond-core/index.md)
