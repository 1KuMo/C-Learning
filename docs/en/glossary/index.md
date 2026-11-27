# C glossary

Short definitions, examples and links to the detailed course. Some terms in running text also show a tooltip in the course pages.

??? note "char"
    **Definition.** An integer type of at least 8 bits, used for characters and bytes.

    ```c
    char c = 'A';
    ```

    See: [1. Variables, types, and expressions](../course/index.md#1-variables-types-and-expressions).


??? note "array"
    **Definition.** A contiguous sequence of elements of the same type; indices run from 0 to n-1.

    ```c
    int t[3] = {10, 20, 30};
    int x = t[1];
    ```

    See: [4. Arrays](../course/index.md#4-arrays).


??? note "pointer"
    **Definition.** A variable holding the memory address of another variable.

    ```c
    int x = 5;
    int *p = &x;
    ```

    See: [7. Pointers and addresses](../course/index.md#7-pointers-and-addresses).


??? note "malloc"
    **Definition.** Allocates a block on the heap and returns its address, or NULL on failure.

    ```c
    int *t = malloc(3 * sizeof *t);
    if (t != NULL) { /* use */ }
    free(t);
    ```

    See: [9. Dynamic allocation](../course/index.md#9-dynamic-allocation).


??? note "realloc"
    **Definition.** Resizes an allocated block; use a temporary pointer and handle a zero size explicitly.

    ```c
    if (n == 0) { free(t); t = NULL; }
    else {
        int *tmp = realloc(t, n * sizeof *t);
        if (tmp != NULL) t = tmp;
    }
    ```

    See: [9. Dynamic allocation](../course/index.md#9-dynamic-allocation).


??? note "NULL"
    **Definition.** The null pointer: a sentinel value that does not point to a valid object.

    ```c
    int *p = NULL;
    if (p != NULL) { /* ... */ }
    ```

    See: [7. Pointers and addresses](../course/index.md#7-pointers-and-addresses).


??? note "sizeof"
    **Definition.** Operator giving the size in bytes of a type or an expression.

    ```c
    size_t n = sizeof *t;
    ```

    See: [9. Dynamic allocation](../course/index.md#9-dynamic-allocation).


??? note "static"
    **Definition.** Gives a local variable static lifetime, or limits a file-scope name to its translation unit.

    ```c
    static int counter = 0;
    ```

    See: [5. Functions and procedures](../course/index.md#5-functions-and-procedures).


??? note "base case"
    **Definition.** The smallest instance of a recursive problem, solved directly without another call; it makes termination possible.

    ```c
    if (n <= 1) return 1;  /* base case of factorial */
    ```

    See: [6. Recursion, §6.2](../course/index.md#62-base-cases-and-boundary-values).


??? note "call stack"
    **Definition.** Memory area that reserves, for each function call, its parameters, local variables and return address.

    ```text
    factorial(4) waits for factorial(3), which waits for factorial(2)...
    ```

    See: [6. Recursion, §6.4](../course/index.md#64-call-stack-descent-and-return).


??? note "struct"
    **Definition.** A composite type grouping several named fields.

    ```c
    typedef struct { int x; int y; } Point;
    Point p = {1, 2};
    ```

    See: [10. Structures and typedef](../course/index.md#10-structures-and-typedef).
