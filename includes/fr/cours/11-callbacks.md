## 11. Fonctions de bibliothèque, callbacks et `qsort`

Une fonction peut recevoir un pointeur vers une autre fonction (callback). Signature typique :

```c
int apply_one(int value, int (*f)(int));
```

`qsort` de `<stdlib.h>` prend une fonction de comparaison :

```c
int compare_ints(const void *a, const void *b) {
    int x = *(const int *)a;
    int y = *(const int *)b;
    return (x > y) - (x < y); // éviter x-y, qui peut déborder
}
```
Le comparateur retourne un nombre négatif, zéro ou positif. Ne pas retourner `x-y` pour des valeurs extrêmes. Pour ordre décroissant, inverser la logique de comparaison sans risque de débordement.

Appel complet :

```c
#include <stdlib.h>

int values[] = {5, -2, 9, 0};
size_t n = sizeof values / sizeof values[0];
qsort(values, n, sizeof values[0], compare_ints);
/* values contient maintenant -2, 0, 5, 9. */
```

Les quatre arguments sont : l’adresse du premier élément, le nombre d’éléments, la taille d’un élément, puis le comparateur. Le comparateur doit être cohérent : si `cmp(a,b) < 0`, alors `cmp(b,a) > 0`.

[Fiche d'exercices — Callbacks et qsort](../exercices/fiches/03_Pointeurs.md)

!!! warning "Erreur fréquente — comparateur `qsort`"
    Après cast et déréférencement, ne retournez pas `x - y` : le résultat peut déborder. Utilisez `(x > y) - (x < y)`.

> **Voir aussi** : [Aide-mémoire — Structures et callbacks](aide-memoire/06-structures-callbacks.md).
