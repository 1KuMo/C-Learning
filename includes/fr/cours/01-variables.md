## 1. Variables, types et expressions

Une variable possède un type, un nom, une valeur et une durée de vie. En C, les types courants sont `char`, `int`, `long`, `float`, `double` et les types dérivés. Utiliser `sizeof(type)` pour connaître la taille en octets (elle dépend de la plateforme).

```c
int age = 18;
double moyenne = 14.25;
char lettre = 'A';
```

### Entrée et sortie

`printf` affiche ; `scanf` lit et doit recevoir l'adresse des variables à remplir.

```c
int n;
if (scanf("%d", &n) != 1) {
    fprintf(stderr, "Entrée invalide\n");
    return 1;
}
printf("n = %d\n", n);
```
Formats fréquents : `%d` / `%i` int, `%u` unsigned, `%ld` long, `%f` float/double à `printf`, `%f` float à `scanf`, `%lf` double à `scanf`, `%c` caractère, `%s` chaîne, `%zu` pour `size_t`. `size_t` est le type non signé des tailles et indices, défini dans `<stddef.h>`. Ne pas utiliser un format incompatible avec le type.

### Opérateurs

- Arithmétiques : `+ - * / %` (`%` pour entiers).
- Comparaison : `== != < <= > >=` (une comparaison produit 0 ou 1).
- Logiques : `&& || !` (court-circuit).
- Affectation : `=`, `+=`, `-=`, `*=`, `/=`.
- Incrément : `++i`, `i++` (la valeur de l'expression diffère dans certains contextes).
- Conversion : `int x = (int)3.8;` tronque vers zéro.

Attention à la division entière : `7 / 2` vaut `3`; `7.0 / 2` vaut `3.5`. Éviter les dépassements d'entiers et les divisions par zéro. Les priorités peuvent être rendues explicites avec des parenthèses.

!!! warning "Erreur fréquente — `=` ou `==`"
    `if (x = 3)` affecte 3 puis teste la valeur ; utilisez `if (x == 3)` pour comparer.
    Avec `scanf`, `scanf("%d", x)` (sans `&`) écrit à une adresse invalide ; la forme correcte est `scanf("%d", &x)`.

> **Voir aussi** : [Aide-mémoire — Bases et types](aide-memoire/01-bases.md) · [Exercices — fiche 1](../exercices/fiches/01_Variables_Si_Boucles.md).
