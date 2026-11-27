## 13. Searching and sorting

### Searching
- Linear: scan elements, `O(n)`.
- Binary: requires sorted data; halve the interval each step, `O(log n)`.
- Min/max: one scan, `O(n)`.
- Two-sum with two pointers: on sorted data, move left/right based on the sum.

### Basic sorts
- Selection: choose minimum of unsorted part, `O(n²)`.
- Insertion: insert each element into sorted prefix, worst-case `O(n²)`, stable.
- Bubble: swap adjacent elements; early stop if no swap, worst-case `O(n²)`.

Binary-search trace on `[1, 3, 5, 7, 9, 11]` with `x = 9`:

| Step | `lo` | `hi` | `mid` | `a[mid]` | Decision |
|---:|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 3 | 7 | `lo = 4` |
| 2 | 4 | 6 | 5 | 11 | `hi = 5` |
| 3 | 4 | 5 | 4 | 9 | found |

The middle is computed as `lo + (hi - lo) / 2` to avoid overflow in `lo + hi`.

Merge trace for `[4, 1, 3, 2]`: `[4,1]` and `[3,2]` become `[1,4]` and `[2,3]`, then merging gives `[1,2,3,4]`. Division depth is logarithmic and each merge is linear in the number of elements.

Exercises 8-20 in [sheet 6](../exercises/sheets/06_Sort-Search-Lists.md) assume the methods below; read [Beyond the core, §§3-7](../beyond-core/index.md#3-choosing-a-sort) first.

### Advanced sorts in the exercise scope
- Merge sort: divide, sort, merge; `O(n log n)`, stable, auxiliary memory.
- Quicksort: partition around pivot; average `O(n log n)`, worst `O(n²)`.
- Counting sort: for a limited integer range `[0,k]`; `O(n+k)`.
- LSD radix: process digits right-to-left with a stable sort; simple form supports nonnegative integers.
- Heap sort: build max-heap and extract; `O(n log n)`, in-place, unstable.
- Quickselect: partition to find kth element without sorting the entire array.
- Deduplication: compact unique values in a sorted array in-place.

[Exercise sheet — Sorting and searching](../exercises/sheets/06_Sort-Search-Lists.md)

> **See also**: [Cheat sheet — Lists, searching and sorting](cheat-sheets/07-lists-sorting.md).
