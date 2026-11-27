# Functions & Procedures (Algo + C)

> **Course prerequisites**: [1. Variables, types, and expressions](../../course/index.md#1-variables-types-and-expressions) · [4. Arrays](../../course/index.md#4-arrays) · [5. Functions and procedures](../../course/index.md#5-functions-and-procedures) · [6. Recursion](../../course/index.md#6-recursion) · [7. Pointers](../../course/index.md#7-pointers-and-addresses) · [8. Strings](../../course/index.md#8-strings) · [13. Searching and sorting](../../course/index.md#13-searching-and-sorting).
> Appendix: [§16 Calculation and strings](../../course/appendix/index.md#16-additional-calculation-and-string-exercises).
> **Cheat sheets**: [Functions and recursion](../../course/cheat-sheets/04-functions-recursion.md) · [Arrays and strings](../../course/cheat-sheets/03-arrays-strings.md) · [Lists, searching and sorting](../../course/cheat-sheets/07-lists-sorting.md).

> Statements only; no solutions are provided. [Source PDF](02_Functions.pdf) keeps the same statements as a reference.

## Exercise 1 — Linear function

Statement. Write a function `f (x)` = 3x + 2 that returns the value for an integer x.

## Exercise 2 — Swap procedure

Statement. Write a procedure that swaps two integers.

## Exercise 3 — Even predicate

Statement. Write `is_even(n)` returning 1 if n is even, 0 otherwise (or a `bool` with `<stdbool.h>`).

## Exercise 4 — Maximum of three (function)

Statement. Write `max3(a,b,c)`.

## Exercise 5 — Factorial (recursive)

Statement. Write a recursive `fact(n)` (n ≥ 0).

## Exercise 6 — Fibonacci (recursive)

Statement. Write `fib(n)` with `fib(0) = 0`, `fib(1) = 1` and `fib(n) = fib(n-1) + fib(n-2)`.

## Exercise 7 — Fast exponentiation (binary exponentiation)

Statement. Write `pow_int(a,n)` for integers a, n ≥ 0. Recurrence: `pow_int(a,0) = 1`; if n is even, `pow_int(a,n) = pow_int(a*a,n/2)`; otherwise `a * pow_int(a,n-1)`.

## Exercise 8 — GCD (recursive Euclid)

Statement. Write a recursive `gcd(a,b)`.

## Exercise 9 — LCM using GCD

Statement. Write `lcm(a,b)` using gcd.

## Exercise 10 — Sum and average of an array

Statement. Functions `sum(T,n)` and `average(T,n)`.

## Exercise 11 — Min & Max with output parameters (procedure)

Statement. Procedure `minmax(T,n, min, max)`.

## Exercise 12 — Sequential search

Statement. `index_of(T,n,x)` returns the index or −1.

## Exercise 13 — Binary search (sorted array)

Statement. `bsearch_int(T,n,x)` returns the index or −1.

## Exercise 14 — Bubble sort (procedure)

Statement. Procedure `bubble_sort(T,n)`.

## Exercise 15 — Vowel count (string function)

Statement. `nb_vowels(s)` ignoring case.

## Exercise 16 — Palindrome (function)

Statement. `is_palindrome(s)` (ignore spaces and case).

## Exercise 17 — String reversal (procedure)

Statement. `reverse(s)` reverses a string in place.

## Exercise 18 — Matrix: trace (function) and transposition (procedure)

Statement. For a square N × N matrix, write `trace(A,N)` and `transpose(A,N)`.

## Exercise 19 — Variance (function)

Statement. Write `variance(T,n)` (population variance) and std_dev.

## Exercise 20 — Primality test & next prime

Statement. Write `is_prime(n)` and `next_prime(n)`.
