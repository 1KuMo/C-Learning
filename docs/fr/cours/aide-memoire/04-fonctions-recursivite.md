# Aide-mémoire — Fonctions et récursivité

Couvre les chapitres 5-6 du [cours détaillé](../index.md).<br>
En-têtes : `<stddef.h>` pour `size_t`.

## Syntaxes essentielles

| Syntaxe | Rôle |
|---|---|
| `int f(int x);` | prototype |
| `return valeur;` | retour unique |
| `void minmax(const int t[], size_t n, int *min, int *max);` | paramètres de sortie |
| `if (n <= 1) return 1;` | cas de base de la factorielle |
| `return n * fact(n - 1);` | appel plus petit + opération en attente |
| `static int counter;` | variable à durée de vie statique |

## Règles à retenir

- Écrire le contrat en une phrase avant le code.
- Une récursion valide a un **cas de base atteignable** et une **mesure qui diminue strictement**.
- L’opération en attente s’exécute au retour, pas pendant la descente : `fact(3)` descend `3 → 2 → 1`, puis rend `1 → 2 → 6`.
- Les arguments simples sont passés par valeur : `swap_wrong(int a, int b)` n’échange pas les variables de l’appelant.
- Un tableau passé à une fonction devient un pointeur : transmettre aussi sa taille avec `size_t n`.
- Ne jamais retourner l’adresse d’une variable locale.
- `0!` à `20!` tiennent dans un `unsigned long long` 64 bits.

## Exemple minimal

```c
/* fact(n) retourne n! pour 0 <= n <= 20. */
unsigned long long fact(unsigned n) {
    if (n <= 1) return 1;              /* cas de base */
    return n * fact(n - 1);            /* n diminue ; multiplication en attente */
}
```

## Diagnostic rapide

| Symptôme | Cause probable | Vérification |
|---|---|---|
| « stack overflow » | cas de base absent ou mesure non décroissante | `if (n <= 1) return 1;` puis `fact(n - 1)` |
| tous les `n > 1` donnent `1` | appel récursif sans `return` | `return n * fact(n - 1);` |
| `fact(0)` donne une valeur énorme | test `n != 1` puis `n - 1` sur `0` | tester `n <= 1` **avant** de soustraire |
| `fib(n)` devient très lent | sous-problèmes recalculés | version itérative ou mémoïsation |

## Erreurs fréquentes

!!! warning "Pas de cas de base"
    Code incorrect : `return fact(n);`<br>
    Pourquoi : `n` ne diminue jamais, la pile d’appels se remplit.<br>
    Correction : `return n * fact(n - 1);` après `if (n <= 1) return 1;`

!!! warning "`return` oublié sur l’appel"
    Code incorrect : `fact(n - 1); return 1;`<br>
    Pourquoi : la valeur calculée est ignorée ; tous les `n > 1` donnent `1`.<br>
    Correction : `return n * fact(n - 1);`

!!! warning "Test de base trop tardif"
    Code incorrect : `if (n != 1) return n * fact(n - 1);` avec `n == 0`<br>
    Pourquoi : `n - 1` devient `UINT_MAX` (type non signé).<br>
    Correction : tester `n <= 1` avant toute soustraction.

!!! warning "Fibonacci récursif naïf"
    Code incorrect : `return fib(n - 1) + fib(n - 2);` sans autre précaution<br>
    Pourquoi : les mêmes sous-problèmes sont recalculés, coût exponentiel.<br>
    Correction : version itérative de la fiche 1 ou mémoïsation.

!!! warning "`return &local;`"
    Code incorrect : retourner l’adresse d’une variable locale.<br>
    Pourquoi : l’adresse devient invalide après le retour de la fonction.<br>
    Correction : allouer un bloc ou passer un pointeur fourni par l’appelant.

## Aller plus loin

- [Cours — §6.9 Méthode de débogage](../index.md#69-erreurs-frequentes-et-methode-de-debogage)
- [Fiche 2 — Préparation et ex. 5-8](../../exercices/fiches/02_Fonctions.md)
- [Fiche 6 — ex. 8, tri fusion](../../exercices/fiches/06_Tri-Recherche-Listes.md)
- [Glossaire — cas de base / pile d’appels](../../glossaire/index.md)
