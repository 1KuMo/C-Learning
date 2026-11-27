## 5. Fonctions et procédures

Une fonction encapsule une tâche et possède un type de retour. Une fonction `void` ne retourne pas de valeur. Les prototypes annoncent la signature avant utilisation.

```c
int max3(int a, int b, int c);

int max3(int a, int b, int c) {
    int m = (a > b) ? a : b;
    return (m > c) ? m : c;
}
```

Les arguments sont transmis par valeur : modifier un paramètre simple ne modifie pas la variable appelante. Pour modifier une variable de l'appelant, transmettre un pointeur. Les variables locales sont limitées à leur bloc. Éviter les variables globales pour l'état ordinaire.

Par exemple, dans `max3(2, 7, 5)`, `m` vaut d’abord `7`, puis la fonction retourne `7`. Chaque appel possède ses propres paramètres et variables locales.

```c
void swap_wrong(int a, int b) {
    int tmp = a;
    a = b;
    b = tmp;
}
```

Cette fonction échange seulement deux copies : `x` et `y` chez l’appelant ne changent pas. La version correcte avec des pointeurs arrive au chapitre 7.

### Plusieurs résultats

Le C retourne une valeur unique directement. Pour produire plusieurs résultats, utiliser des paramètres pointeurs de sortie, une structure retournée, ou remplir un tableau de sortie (le C ne retourne pas de tableau par valeur).

```c
void minmax(const int a[], size_t n, int *min, int *max);
```
Toujours vérifier les préconditions (par exemple `n > 0` et pointeurs valides).

[Fiche d'exercices — Fonctions](../exercices/fiches/02_Fonctions.md)

> **Voir aussi** : [Aide-mémoire — Fonctions et récursivité](aide-memoire/04-fonctions-recursivite.md).
