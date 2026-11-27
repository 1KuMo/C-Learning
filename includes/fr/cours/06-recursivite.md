## 6. Récursivité

Une fonction récursive s'appelle elle-même. Ce n'est pas une boucle déguisée : elle résout un problème en se confiant un **problème plus petit du même type**, puis recombine le résultat.

Avant d'écrire le code, trois questions suffisent :

1. Quel est le **cas de base**, c'est-à-dire le cas le plus petit que l'on sait résoudre directement ?
2. Quel appel plus petit fait-on ?
3. Quelle valeur ou quelle action reste-t-il à faire après le retour de cet appel ?

### 6.1 L'idée récursive

Commencer par un exemple sans valeur de retour permet de voir l'auto-appel seul :

```c
#include <stdio.h>

void countdown(unsigned n) {
    if (n == 0) return;       /* cas de base */
    printf("%u ", n);
    countdown(n - 1);          /* problème plus petit */
}
```

`countdown(3)` affiche `3 2 1 `. L'exécution ne « tourne pas en boucle » dans une seule frame : chaque appel possède sa propre variable `n`. L'appel courant attend que l'appel suivant soit terminé avant de continuer.

**Contrat de `countdown(n)`** : afficher les entiers de `n` jusqu'à `1`, ou ne rien faire si `n == 0`.

### 6.2 Cas de base et cas limites

Le cas de base doit être **atteignable** depuis tout appel valide. Il peut être unique ou multiple :

- factorial : `n == 0` ou `n == 1` donnent directement `1` ;
- Fibonacci : `n == 0` donne `0` et `n == 1` donne `1` ;
- intervalle vide : `n == 0` ou `lo >= hi` donnent `0` ou « pas trouvé ».

```c
unsigned long long factorial(unsigned n) {
    if (n <= 1) return 1;              /* cas de base */
    return n * factorial(n - 1);       /* appel plus petit + combinaison */
}
```

Avec un `unsigned long long` de 64 bits, seules les factorielles de `0` à `20` sont représentables. Au-delà, le résultat est faux par débordement : il faut le rejeter ou utiliser une autre représentation.

### 6.3 Progression et terminaison

Il faut toujours pouvoir nommer une **mesure qui diminue strictement** d'un appel au suivant. C'est cette mesure, et non la seule présence d'un `if`, qui garantit la terminaison.

| Fonction | Appel récursif | Mesure qui diminue |
|---|---|---|
| `factorial(n)` | `factorial(n - 1)` | `n` |
| `pgcd(a, b)` | `pgcd(b, a % b)` | `b`, car `a % b < b` |
| `pow_int(a, n)` | `pow_int(a, n / 2)` | `n/2` |
| `sum_prefix(a, n)` | `sum_prefix(a, n - 1)` | `n` |
| recherche sur `[lo, hi)` | `[lo, mid)` ou `[mid+1, hi)` | `hi - lo` |

!!! warning "Erreur fréquente — progression absente"
    ```c
    unsigned long long fact(unsigned n) {
        if (n <= 1) return 1;
        return fact(n);          /* n ne diminue jamais */
    }
    ```
    Le cas de base existe, mais n'est jamais atteint : la pile d'appels se remplit jusqu'à l'épuisement.
    Correction : `return n * fact(n - 1);`.

### 6.4 Pile d'appels, descente et retour

À chaque appel, le compilateur réserve une **pile d'appels** : une zone contenant les paramètres, la variable locale et l'adresse de retour de cet appel. Traçons `factorial(4)`.

**Phase de descente :**

| Profondeur | Appel | `n` | Opération en attente |
|---:|---|---:|---|
| 1 | `factorial(4)` | 4 | `4 * factorial(3)` |
| 2 | `factorial(3)` | 3 | `3 * factorial(2)` |
| 3 | `factorial(2)` | 2 | `2 * factorial(1)` |
| 4 | `factorial(1)` | 1 | aucun appel, retour `1` |

**Phase de retour :**

```text
factorial(2) = 2 * 1 = 2
factorial(3) = 3 * 2 = 6
factorial(4) = 4 * 6 = 24
```

Le dernier appel est le premier à rendre sa valeur : c'est une structure LIFO (*last in, first out*). L'opération en attente est exécutée pendant le retour, pas pendant la descente.

Une profondeur trop grande épuise la pile. En C, ne supposez pas que le compilateur transformera automatiquement une récursion terminale en boucle.

### 6.5 Valeurs de retour et combinaison

La valeur calculée par un appel peut être combinée de trois façons :

- **une multiplication avec un appel** : `n * factorial(n - 1)` ;
- **deux appels indépendants** : `fib(n - 1) + fib(n - 2)` ;
- **diviser, résoudre, fusionner** : le tri fusion, vu plus loin.

```c
unsigned long long fib(unsigned n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```

Ici, chaque niveau crée deux appels. `fib(5)` ne fait pas seulement « cinq étapes » : il recalcule plusieurs fois les mêmes sous-problèmes. Le résultat est juste, le coût est exponentiel. La version itérative de la [fiche 1](../exercices/fiches/01_Variables_Si_Boucles.md) est préférable dès que la performance compte.

### 6.6 Récursivité à plusieurs paramètres

Plusieurs paramètres ne changent pas la méthode : on identifie celui ou ceux qui portent la progression, et on vérifie les invariants.

```c
unsigned pgcd(unsigned a, unsigned b) {
    if (b == 0) return a;
    return pgcd(b, a % b);
}
```

`pgcd(12, 8)` donne `pgcd(8, 4)`, puis `pgcd(4, 0)`, puis `4`. La mesure qui diminue est `b` : le reste `a % b` est toujours strictement plus petit que `b`.

La puissance rapide montre une combinaison différée :

```c
unsigned long long pow_int(unsigned long long a, unsigned n) {
    if (n == 0) return 1;
    if (n % 2 == 0) {
        unsigned long long h = pow_int(a, n / 2);
        return h * h;                  /* combinaison après le retour */
    }
    return a * pow_int(a, n - 1);
}
```

Quand `n` est pair, on ne fait pas deux appels : on calcule une fois `a^(n/2)`, puis on élève le résultat au carré.

### 6.7 Récursivité sur les tableaux et les intervalles

Les tableaux sont déjà connus au chapitre 4. Une somme de préfixe évite toute arithmétique de pointeur et montre comment transmettre la taille :

```c
#include <stddef.h>

unsigned long long sum_prefix(const int a[], size_t n) {
    if (n == 0) return 0;              /* tableau vide */
    return (unsigned long long)a[n - 1] + sum_prefix(a, n - 1);
}
```

`sum_prefix(a, 3)` traite `a[2]`, puis `a[1]`, puis `a[0]`. La mesure qui diminue est `n`.

Une recherche sur intervalle semi-ouvert `[lo, hi)` utilise deux bornes :

```c
#include <stddef.h>

int find_rec(const int a[], size_t lo, size_t hi, int x) {
    if (lo >= hi) return 0;            /* intervalle vide */
    size_t mid = lo + (hi - lo) / 2;
    if (a[mid] == x) return 1;
    if (a[mid] < x) return find_rec(a, mid + 1, hi, x);
    return find_rec(a, lo, mid, x);
}
```

L'invariant est « la zone encore à examiner est exactement `[lo, hi)` ». À chaque appel, cette zone diminue. C'est le modèle utilisé par le tri fusion de la [fiche 6](../exercices/fiches/06_Tri-Recherche-Listes.md).

### 6.8 Récursivité ou itération

Les deux versions calculent la même somme, mais pas de la même manière :

=== "Itératif"

    ```c
    unsigned long long sum_loop(const int a[], size_t n) {
        unsigned long long s = 0;
        for (size_t i = 0; i < n; ++i) s += (unsigned long long)a[i];
        return s;
    }
    ```

=== "Récursif"

    ```c
    unsigned long long sum_prefix(const int a[], size_t n) {
        if (n == 0) return 0;
        return (unsigned long long)a[n - 1] + sum_prefix(a, n - 1);
    }
    ```

Choisir la récursivité quand la structure du problème est naturellement récursive (arbre, intervalle qui se divise, liste). Choisir la boucle quand la profondeur peut être grande ou que le même sous-problème serait recalculé plusieurs fois. Comparer aussi la lisibilité : une récursion claire vaut mieux qu'une boucle avec un état difficile à suivre, mais pas l'inverse.

Voir aussi [Aller plus loin, §2](../aller-plus-loin/index.md#2-recursion-arbre-dappels-cout-et-alternatives) pour le coût et les arbres d'appels.

### 6.9 Erreurs fréquentes et méthode de débogage

| Erreur | Pourquoi ça échoue | Correction |
|---|---|---|
| `fact(n)` sans cas de base | aucun appel ne s'arrête | ajouter `if (n <= 1) return 1;` |
| `return fact(n);` | la mesure ne diminue pas | appeler sur `n - 1`, `n/2` ou un intervalle plus court |
| `if (n != 1) return n * fact(n - 1);` | avec `n == 0`, `n - 1` devient `UINT_MAX` | tester `n <= 1` **avant** de soustraire |
| appel récursif sans `return` | la valeur calculée est perdue | `return` explicite sur chaque chemin |
| `fib(n)` naïf | sous-problèmes recalculés | version itérative ou mémoïsation |

Méthode pratique en cinq étapes :

1. Écrire le contrat de la fonction en une phrase.
2. Nommer le cas de base et vérifier qu'il est atteignable.
3. Nommer la mesure qui diminue strictement.
4. Tracer à la main `n = 0`, `n = 1` et `n = 2` en notant l'opération en attente.
5. Compiler avec `-Wall -Wextra -Wpedantic` : un chemin sans `return` est un avertissement à corriger, pas une opinion.

!!! warning "Erreur fréquente — `return` oublié"
    ```c
    unsigned long long fact(unsigned n) {
        if (n <= 1) return 1;
        fact(n - 1);                /* résultat calculé puis ignoré */
        return 1;                   /* tous les n > 1 donnent 1 */
    }
    ```
    Correction : `return n * fact(n - 1);`.

> **Voir aussi** : [Aide-mémoire — Fonctions et récursivité](aide-memoire/04-fonctions-recursivite.md) · [Exercices — fiche 2, exercices 5-8 et préparation](../exercices/fiches/02_Fonctions.md) · [Exercices — fiche 6, tri fusion](../exercices/fiches/06_Tri-Recherche-Listes.md).
