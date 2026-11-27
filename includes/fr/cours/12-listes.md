## 12. Listes chaînées

Une liste simplement chaînée est constituée de nœuds contenant une donnée et un pointeur vers le nœud suivant. La tête peut être `NULL`.

```c
typedef struct Node {
    int value;
    struct Node *next;
} Node;
```

- insertion en tête : nouveau nœud pointe vers l'ancienne tête, puis la tête change;
- insertion en queue : parcourir jusqu'au dernier nœud, ou conserver un pointeur de queue;
- suppression : relier le précédent au suivant et libérer le nœud retiré;
- longueur : parcourir en comptant;
- inversion : maintenir `prev`, `current`, `next`;
- fusion de listes triées : avancer les deux curseurs en choisissant le plus petit;
- cycle : tortue-lièvre de Floyd, deux pointeurs avançant à vitesses différentes.

Les fonctions qui modifient la tête doivent recevoir `Node **head` ou retourner la nouvelle tête. Ne jamais utiliser un nœud après `free`.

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

Avec `Node **head`, on modifie l’appelant. Une suppression doit sauvegarder le maillon suivant avant de libérer :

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

Invariant : `cur` désigne toujours l’adresse du maillon à examiner ; `*cur` est ce maillon ou `NULL`.

[Fiche d'exercices — Listes chaînées](../exercices/fiches/06_Tri-Recherche-Listes.md)

> **Voir aussi** : [Aide-mémoire — Listes, recherche et tri](aide-memoire/07-listes-tri-recherche.md).
