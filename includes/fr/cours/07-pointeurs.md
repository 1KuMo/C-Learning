## 7. Pointeurs et adresses

Un pointeur contient une adresse d'objet (ou vaut `NULL`). `&x` donne l'adresse de `x`; `*p` accède à l'objet pointé.

```c
int x = 42;
int *p = &x;
*p = 50; // x devient 50
```

Représentation simplifiée :

```text
x : [ 50 ]      p : [ adresse de x ]
        ^                     |
        +---- *p -------------+
```

`&x` donne l’adresse de la case `x` ; `*p` désigne cette même case. Les deux opérations sont inverses.

!!! warning "Erreur fréquente — pointeur non initialisé"
    `int *p; *p = 3;` écrit à une adresse quelconque : comportement indéfini.
    Correction : initialiser `p` avec `&x`, `malloc`, ou `NULL`, puis vérifier avant déréférencement.

Ne déréférencer qu'un pointeur valide, correctement aligné et pointant vers un objet vivant. `NULL` est une valeur sentinelle, pas une adresse utilisable. `%p` affiche une adresse : passer `(void *)p`.

### Arithmétique de pointeurs

Si `p` pointe sur un élément d'un tableau, `p + 1` désigne l'élément suivant. L'arithmétique n'est valide qu'à l'intérieur du tableau ou juste après sa fin (sans déréférencer cette dernière position). L'indice `a[i]` équivaut à `*(a + i)`.

```c
const int *p = a;
for (size_t i = 0; i < n; ++i, ++p) { /* lire *p */ }
```

### `const` avec pointeurs

- `const int *p` : on ne modifie pas l'int via `p`.
- `int *const p` : l'adresse stockée dans `p` ne change pas.
- `const int *const p` : ni l'adresse ni la valeur pointée ne changent via ce nom.

[Fiche d'exercices — Pointeurs](../exercices/fiches/03_Pointeurs.md)

> **Voir aussi** : [Aide-mémoire — Pointeurs et mémoire](aide-memoire/05-pointeurs-memoire.md).
