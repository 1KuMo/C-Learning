# C glossary

Short definitions, examples and links to the detailed course. Defined terms also show a tooltip in the course pages.

??? note "char"
    **Définition.** An integer type of at least 8 bits, used for characters and bytes.

    ```c
    char c = 'A';
    ```

    Voir : [1. Variables, types, and expressions](../course/index.md#1-variables-types-and-expressions).


??? note "array"
    **Définition.** A contiguous sequence of elements of the same type; indices run from 0 to n-1.

    ```c
    int t[3] = {10, 20, 30};
    int x = t[1];
    ```

    Voir : [4. Arrays](../course/index.md#4-arrays).


??? note "pointer"
    **Définition.** A variable holding the memory address of another variable.

    ```c
    int x = 5;
    int *p = &x;
    ```

    Voir : [7. Pointers and addresses](../course/index.md#7-pointers-and-addresses).


??? note "malloc"
    **Définition.** Allocates a block on the heap and returns its address, or NULL on failure.

    ```c
    int *t = malloc(3 * sizeof *t);
    if (t != NULL) { /* use */ }
    free(t);
    ```

    Voir : [9. Dynamic allocation](../course/index.md#9-dynamic-allocation).


??? note "realloc"
    **Définition.** Resizes an allocated block; use a temporary pointer and handle a zero size explicitly.

    ```c
    int *tmp = realloc(t, n * sizeof *t);
    if (tmp != NULL) t = tmp;
    ```

    Voir : [9. Dynamic allocation](../course/index.md#9-dynamic-allocation).


??? note "NULL"
    **Définition.** The null pointer: a sentinel value that does not point to a valid object.

    ```c
    int *p = NULL;
    if (p != NULL) { /* ... */ }
    ```

    Voir : [7. Pointers and addresses](../course/index.md#7-pointers-and-addresses).


??? note "sizeof"
    **Définition.** Operator giving the size in bytes of a type or an expression.

    ```c
    size_t n = sizeof *t;
    ```

    Voir : [9. Dynamic allocation](../course/index.md#9-dynamic-allocation).


??? note "static"
    **Définition.** Gives a local variable static lifetime, or limits a file-scope name to its translation unit.

    ```c
    static int counter = 0;
    ```

    Voir : [5. Functions and procedures](../course/index.md#5-functions-and-procedures).


??? note "struct"
    **Définition.** A composite type grouping several named fields.

    ```c
    typedef struct { int x; int y; } Point;
    Point p = {1, 2};
    ```

    Voir : [10. Structures and typedef](../course/index.md#10-structures-and-typedef).
