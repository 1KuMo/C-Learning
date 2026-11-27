# Aide-mémoire — Listes, recherche et tri

Couvre les chapitres 12-13 du [cours détaillé](../index.md).<br>
En-têtes : `<stdlib.h>` pour `malloc` et `free`.

## Syntaxes essentielles

| Syntaxe | Rôle |
|---|---|
| `struct Node { int v; struct Node *next; };` | maillon |
| `head = new_node;` | insertion en tête |
| `while (p != NULL) { p = p->next; }` | parcours |
| `bsearch(&x, t, n, sizeof *t, cmp)` | recherche dichotomique |
| `qsort` | tri générique |

## Règles à retenir

- La recherche dichotomique exige un tableau trié.
- Une insertion en tête modifie `head` : passer un double pointeur.
- Libérer chaque maillon.
- `O(n log n)` pour tri fusion / tas ; `O(n²)` pour les tris simples.

## Exemple minimal

```c
void push_front(Node **head, int v) {
    Node *n = malloc(sizeof *n);
    if (n != NULL) { n->v = v; n->next = *head; *head = n; }
}
```

## Diagnostic rapide

| Symptôme | Cause probable | Vérification |
|---|---|---|
| La liste reste vide après `push_front(head, v)` | `head` transmis par valeur | `push_front(&head, v)` avec `Node **head` |
| Nœud perdu après suppression | maillon suivant non sauvegardé | garder `next` avant `free` |
| Recherche dichotomique fausse | tableau non trié ou borne mal calculée | trier puis `lo + (hi - lo) / 2` |
| Fuite mémoire | maillons jamais libérés | parcourir et `free` chaque nœud |

## Erreurs fréquentes

!!! warning "`push_front(head, v)` avec `head` par valeur"
    tête jamais mise à jour.
    Correction : `push_front(&head, v)`

!!! warning "recherche dichotomique sur tableau non trié"
    résultat faux.
    Correction : trier d’abord

!!! warning "Abandonner la liste sans libérer les maillons"
    fuite mémoire (le parcours lui-même est correct).
    Correction : `while (head) { Node *n = head; head = head->next; free(n); }`

## Aller plus loin

- [Fiche 6 — Tri, recherche, listes](../../exercices/fiches/06_Tri-Recherche-Listes.md)
- [Fiche 3 — ex. 17](../../exercices/fiches/03_Pointeurs.md)
- [Aller plus loin](../../aller-plus-loin/index.md)
