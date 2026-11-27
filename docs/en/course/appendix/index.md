# Appendices — checklists and additional exercises

[Back to the core course](../index.md)

## 15. Coverage checklist

- [x] Variables, conversions, expressions, I/O, conditions, loops
- [x] 1D/2D arrays, sums, averages, min/max, matrices, trace/transpose
- [x] Functions, procedures, output parameters, recursion
- [x] Pointers, double pointers, `const`, arithmetic, callbacks
- [x] Strings, length, copy, search, tokenization, in-place editing
- [x] Allocation, reallocation, freeing, dynamic arrays
- [x] Structures, arrays of structures, structure pointers
- [x] Linked lists: operations, merge, reverse, cycles
- [x] Searching, sorting, selection, deduplication
- [x] Text and binary files, simple CSV, copy, transform, statistics

## 16. Additional calculation and string exercises

### GCD, LCM, and primes

Euclid's algorithm computes GCD: while `b != 0`, replace `(a,b)` with `(b,a%b)`. The final nonzero `a` is the GCD. LCM (when handled without overflow) is `a / gcd(a,b) * b`; dividing before multiplying reduces overflow risk.

To test whether `n` is prime, handle `n < 2`, then try divisors while `d <= n / d`, starting at 2 (avoids multiplication overflow). The next-prime problem increments candidates and tests them.

### Quadratic roots

For `ax² + bx + c = 0`, if `a == 0`, handle the linear equation. Otherwise compute `Δ = b² - 4ac`. `Δ > 0` gives two real roots, `Δ == 0` one repeated root, and `Δ < 0` no real roots. Check division and numeric limits.

### Variance and standard deviation

For `n` population values, mean `μ = Σxᵢ/n`; population variance is `Σ(xᵢ-μ)²/n`, and standard deviation is the square root of variance. A two-pass formula is easy to understand. For large data or values close together, a more numerically stable method may be preferable.

### Palindrome and string reversal

Compare characters from both ends, moving toward the center. If spaces and case are ignored, normalize each character before comparing. To reverse in place, swap endpoint characters until the cursors cross; the string must be mutable.

[Exercise sheet — Calculations and strings](../../exercises/sheets/01_Variables_IF_Loops.md)

## 17. Common structures: rules and validation

- **Point / rectangle / circle / box**: geometry; validate nonnegative dimensions and radii.
- **Complex number**: add fields; modulus `sqrt(re*re + im*im)`.
- **Fraction**: denominator must not be zero; normalize using GCD; use a consistent sign convention (e.g. positive denominator).
- **Date**: check leap year; validate month days; calculate day of year by summing preceding months.
- **Time**: normalize seconds/minutes by carrying overflow; define whether hours wrap modulo 24.
- **RGB**: each 8-bit channel is in 0–255 (`unsigned char` is not necessarily 8 bits; use `uint8_t` where available or validate the range); grayscale conversion should specify its formula/approximation.
- **Polynomial**: evaluate `a*x*x + b*x + c`.
- **Statistics**: compute min/max/mean/variance while scanning; handle `n == 0`.
- **Bank account**: validate positive amounts, sufficient funds for withdrawals, and report success/failure. For real currency, avoid naive `double` calculations.

## 18. Matrices and dynamic arrays: additional operations

The trace of a square matrix is the sum of its diagonal `A[i][i]`. Transposition swaps `A[i][j]` and `A[j][i]` for `j > i` in-place for a square matrix. Matrix-vector multiplication computes a sum of products for each row. For flattened matrices, use one consistent index formula and document the dimension.

For dynamic-array `push_back`, when capacity is full, increase capacity (often doubling), call `realloc` through a temporary pointer, then append and update the size. Distinguish `size` (used elements) from `capacity` (reserved storage).

## 19. Detailed exercise coverage

This checklist gathers the topics visible in the six exercise PDFs: output and arithmetic, Celsius/Fahrenheit conversion, maxima, even/odd, quadratic roots, multiplication tables, factorial, Fibonacci, sum to n, digit reversal/count, primality, GCD/LCM, functions and recursion, sum/average/min/max, linear and binary search, selection/insertion/bubble/merge/quick/counting/radix/heap sorts, quickselect, deduplication, two-sum, pointers and output parameters, strings (length/copy/vowels/whitespace/palindrome/reverse/tokenization), matrices (trace/transpose/multiplication/flattened indexing), callbacks and `qsort`, structures (point, rectangle, complex, fraction, student, time, date, RGB, polynomial, circle, matrix, book, box, statistics, person, account), linked lists (push-front/back, deletion, length, reversal, merge, cycle), and files (text, append, binary copy, counters, patterns, replacement, sorted merge, CSV, binary arrays, binary structures, splitting, sorting/deduplication, comparison, tail, CRLF/LF, checksum, byte histogram, reverse, and prefix/header).

[Practice with the exercises](../../exercises/index.md)


---

