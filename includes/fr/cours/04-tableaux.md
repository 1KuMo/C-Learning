## 4. Tableaux

Un tableau statique contient des éléments du même type contigus en mémoire. Ses indices vont de `0` à `n-1`.

```c
int values[5] = {4, 8, 1, 6, 3};
for (size_t i = 0; i < 5; ++i) printf("%d\n", values[i]);
```

Le C ne vérifie pas automatiquement les bornes. Tout accès hors limites est un comportement indéfini. Une fonction recevant un tableau doit aussi recevoir sa taille :

```c
void print_array(const int a[], size_t n);
```

### Un tableau passé à une fonction

Dans `void print_array(const int a[], size_t n)`, le paramètre `a` est ajusté en pointeur vers le premier élément : la taille du tableau appelant n’est pas transmise avec lui. Ainsi `sizeof a` dans `print_array` donne la taille d’un pointeur, pas `n * sizeof(int)`. La taille doit donc toujours être un paramètre distinct.

```c
void print_array(const int a[], size_t n) {
    /* a pointe sur a[0] ; n est la seule source de la longueur. */
    for (size_t i = 0; i < n; ++i) printf("%d\n", a[i]);
}
```

### Tableaux multidimensionnels

```c
int matrix[2][3] = {{1,2,3},{4,5,6}};
```
Parcours : boucle sur les lignes, puis les colonnes. En mémoire, un tableau C est rangé en ordre row-major (ligne par ligne). Pour une matrice carrée aplatie de dimension `N`, l'élément `(i,j)` correspond à `a[i * N + j]`.

!!! warning "Erreur fréquente — indice hors limites"
    Un tableau de `n` éléments va de `t[0]` à `t[n - 1]`. `t[n]` est hors limites ; la boucle doit utiliser `i < n`.

> **Voir aussi** : [Aide-mémoire — Tableaux et chaînes](aide-memoire/03-tableaux-chaines.md) · [Exercices — fiche 1](../exercices/fiches/01_Variables_Si_Boucles.md).
