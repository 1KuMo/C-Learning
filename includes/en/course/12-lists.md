## 12. Linked lists

A singly linked list consists of nodes with data and a pointer to the next node. The head may be `NULL`.
```c
typedef struct Node {
    int value;
    struct Node *next;
} Node;
```
- push-front: new node points to old head, then head changes;
- push-back: traverse to last node or keep a tail pointer;
- deletion: connect predecessor to successor and free removed node;
- length: count nodes during traversal;
- reversal: maintain `prev`, `current`, `next`;
- merge sorted lists: advance two cursors, choosing the smaller;
- cycle detection: Floyd's tortoise-and-hare, pointers at different speeds.

Functions that change the head should receive `Node **head` or return the new head. Never use a node after `free`.

```c
#include <stdlib.h>

void push_front(Node **head, int v) {
    Node *n = malloc(sizeof *n);
    if (n == NULL) return;
    n->value = v;
    n->next = *head;
    *head = n;
}
```

With `Node **head`, the caller’s head is changed. Deletion must save the next node before freeing:

```c
int remove_first(Node **head, int v) {
    Node **cur = head;
    while (*cur != NULL && (*cur)->value != v) cur = &(*cur)->next;
    if (*cur == NULL) return 0;
    Node *victim = *cur;
    *cur = victim->next;
    free(victim);
    return 1;
}
```

Invariant: `cur` always designates the address of the node to examine; `*cur` is that node or `NULL`.

[Exercise sheet — Linked lists](../exercises/sheets/06_Sort-Search-Lists.md)

> **See also**: [Cheat sheet — Lists, searching and sorting](cheat-sheets/07-lists-sorting.md).
