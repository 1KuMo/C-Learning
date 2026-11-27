## 3. Algorithmes élémentaires

### Accumuler et compter

```c
int sum = 0;
int count = 0;
for (int i = 1; i <= n; ++i) { sum += i; ++count; }
```

L’invariant de cette boucle est : avant l’itération `i`, `sum` contient `1 + ... + (i-1)` et `count` vaut `i - 1`. Après l’itération, ils contiennent la somme jusqu’à `i` et `i`. Vérifier cet invariant explique pourquoi l’initialisation à `0` et la condition `i <= n` sont correctes.

### Minimum, maximum et moyenne

Pour un tableau non vide, initialiser `min` et `max` à son premier élément, puis parcourir le reste. La moyenne se calcule avec une somme de type approprié et une division flottante : `(double)sum / n`. Ne jamais supposer que la somme tient forcément dans `int`.

### Échanger deux valeurs

```c
void swap_int(int *a, int *b) {
    int tmp = *a;
    *a = *b;
    *b = tmp;
}
```

Ici `int *a` est un paramètre pointeur et `*a` désigne la valeur pointée : le détail arrive au [chapitre 7](#7-pointeurs-et-adresses).

### Chiffres d'un entier

Le dernier chiffre d'un entier positif est `n % 10`; retirer ce chiffre avec `n /= 10`. Prévoir le cas zéro et les nombres négatifs, notamment `INT_MIN` qui ne peut pas être simplement nié dans un `int`.

> **Voir aussi** : [Aide-mémoire — Conditions et boucles](aide-memoire/02-controle.md) · [Exercices — fiche 1](../exercices/fiches/01_Variables_Si_Boucles.md).
