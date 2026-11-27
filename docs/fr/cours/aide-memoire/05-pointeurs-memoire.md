# Aide-mémoire — Pointeurs et mémoire

Couvre les chapitres 7 et 9 du [cours détaillé](../index.md).<br>
En-têtes : `<stdlib.h>`, `<stddef.h>`, `<stdint.h>` pour `SIZE_MAX`.

## Syntaxes essentielles

| Syntaxe | Rôle |
|---|---|
| `int *p = &x;` | adresse de `x` |
| `*p = 3;` | déréférencement |
| `p + i` | arithmétique de pointeurs |
| `int *p = malloc(n * sizeof *p);` | allocation |
| `free(p);` | libération |
| `realloc(p, new_size)` | redimensionnement |

## Règles à retenir

- Un pointeur non initialisé ne doit jamais être déréférencé.
- Vérifier `malloc` contre `NULL`.
- Une allocation se libère exactement une fois.
- Pour `realloc` : pointeur temporaire, taille nulle et débordement traités séparément.

## Exemple minimal

```c
/* a vaut NULL ou possède un bloc ; new_n est size_t. */
if (new_n == 0) {
    free(a);
    a = NULL;
} else if (new_n > SIZE_MAX / sizeof *a) {
    /* débordement : a inchangé */
} else {
    int *tmp = realloc(a, new_n * sizeof *a);
    if (tmp != NULL) a = tmp;
}
/* tailles mises à jour seulement après succès */
```

## Diagnostic rapide

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Crash dès `*p` | `p` non initialisé ou `NULL` | initialiser avec `&x` ou `malloc`, puis tester |
| Double libération | pointeur laissé après `free` | `free(p); p = NULL;` |
| Ancien bloc perdu après `realloc` | affectation directe à `p` | utiliser `tmp`, puis vérifier avant de remplacer |
| Écriture écrase une zone aléatoire | `malloc` non vérifié | tester `p != NULL` avant d’écrire |

## Erreurs fréquentes

!!! warning "`p = realloc(p, n);`"
    perte de l’ancien bloc en cas d’échec.
    Correction : utiliser `tmp`

!!! warning "`free(p); free(p);`"
    double libération.
    Correction : mettre `p = NULL` après `free`

!!! warning "`*p` avec `p == NULL`"
    comportement indéfini.
    Correction : tester `p != NULL`

## Aller plus loin

- [Fiche 3 — Pointeurs](../../exercices/fiches/03_Pointeurs.md)
- [Glossaire — malloc / realloc / NULL](../../glossaire/index.md)
