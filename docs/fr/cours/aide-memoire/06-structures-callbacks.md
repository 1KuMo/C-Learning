# Aide-mémoire — Structures et callbacks

Couvre les chapitres 10-11 du [cours détaillé](../index.md).<br>
En-têtes : `<stdlib.h>` pour `qsort`.

## Syntaxes essentielles

| Syntaxe | Rôle |
|---|---|
| `typedef struct { int x, y; } Point;` | définition de type |
| `p.x` / `pp->x` | champ direct / via pointeur |
| `int cmp(const void *a, const void *b)` | comparateur |
| `qsort(t, n, sizeof *t, cmp)` | tri générique |

## Règles à retenir

- Le comparateur retourne < 0, 0 ou > 0.
- Caster les `void *` vers le type élémentaire.
- Éviter `a - b` pour comparer des entiers (débordement).
- Ne pas retourner l’adresse d’une structure locale.

## Exemple minimal

```c
typedef struct { int x, y; } Point;

int cmp_x(const void *a, const void *b) {
    int xa = ((const Point *)a)->x;
    int xb = ((const Point *)b)->x;
    return (xa > xb) - (xa < xb);
}
```

## Diagnostic rapide

| Symptôme | Cause probable | Vérification |
|---|---|---|
| `qsort` ne trie pas ou plante | comparateur sans cast de `void *` | caster vers `const Point *` |
| Résultat dépendant des données | comparateur incohérent | vérifier `cmp(a,b) = -cmp(b,a)` et `-1/0/1` |
| `pp.x` refusé par le compilateur | `pp` est un pointeur | écrire `pp->x` |
| Comparaison fausse pour des valeurs extrêmes | `a - b` déborde | `(xa > xb) - (xa < xb)` après cast |

## Erreurs fréquentes

!!! warning "`return a - b;`"
    débordement possible.
    Correction : `(xa > xb) - (xa < xb)` après les casts

!!! warning "`pp.x` avec `pp` pointeur"
    erreur de syntaxe.
    Correction : `pp->x`

!!! warning "comparateur sans cast"
    lecture de type invalide.
    Correction : caster `const Point *`

## Aller plus loin

- [Fiche 4 — Structures](../../exercices/fiches/04_Fonctions-Structures.md)
- [Fiche 3 — callbacks et qsort](../../exercices/fiches/03_Pointeurs.md)
