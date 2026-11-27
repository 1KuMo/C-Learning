## 9. Allocation dynamique

`malloc` réserve des octets; `calloc` réserve et initialise à zéro; `realloc` ajuste une réservation; `free` libère. Les fonctions d'allocation retournent `NULL` en cas d'échec.

```c
size_t n = 10;
int *a = malloc(n * sizeof *a);
if (a == NULL) return 1;
/* utiliser a */
free(a);
a = NULL;
```

Toujours vérifier les calculs de taille (risque de débordement), la réussite de l'allocation et libérer chaque allocation exactement une fois. `realloc` : utiliser un pointeur temporaire pour ne pas perdre l'ancien bloc en cas d'échec.

```c
/* a vaut NULL ou possède un bloc ; new_n est de type size_t. */
if (new_n == 0) {
    free(a);
    a = NULL;
} else if (new_n > SIZE_MAX / sizeof *a) {
    /* Gérer le débordement ; a reste inchangé. */
} else {
    int *tmp = realloc(a, new_n * sizeof *a);
    if (tmp != NULL) {
        a = tmp;
    } else {
        /* Gérer l'échec ; a reste valide. */
    }
}
```

Inclure `<stdlib.h>` et `<stdint.h>`. Mettre à jour la taille/capacité logique uniquement après réussite. Un `realloc` de taille nulle a un comportement indéfini en C23.

Un tableau dynamique à deux dimensions peut être représenté par un tableau de pointeurs (allocations séparées) ou par un bloc contigu. Le bloc contigu simplifie la libération et la localité mémoire.

États possibles de `a` après une tentative de redimensionnement :

| Issue | État de `a` |
|---|---|
| Succès | nouveau bloc, ancien bloc libéré |
| Échec (`tmp == NULL`) | ancien bloc inchangé et toujours valide |
| `new_n == 0` | `a` vaut `NULL` après libération |

Règle de propriété : la fonction qui reçoit un bloc alloué doit préciser si elle le libère ou le rend à l’appelant. Sans indication contraire, l’appelant libère le bloc reçu.

!!! warning "Erreur fréquente — `realloc`"
    `p = realloc(p, n)` perd l’ancien bloc si l’allocation échoue. Utilisez un pointeur temporaire, traitez `n == 0` et vérifiez le débordement de `n * sizeof *p`.

> **Voir aussi** : [Aide-mémoire — Pointeurs et mémoire](aide-memoire/05-pointeurs-memoire.md) · [Exercices — fiche 3](../exercices/fiches/03_Pointeurs.md).
