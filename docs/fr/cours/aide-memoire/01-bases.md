# Aide-mémoire — Bases et types

Couvre les chapitres 0-1 du [cours détaillé](../index.md).<br>
En-têtes : `<stdio.h>` pour `printf` et `scanf`.

## Syntaxes essentielles

| Syntaxe | Rôle |
|---|---|
| `int x = 5;` | déclaration et initialisation |
| `double m = 1.5;` | nombre à virgule |
| `char c = 'A';` | caractère / octet |
| `printf("%d\n", x);` | sortie formatée |
| `scanf("%d", &x);` | entrée : l’adresse est obligatoire |
| `gcc -std=c11 -Wall -Wextra -Wpedantic -g main.c -o main` | compilation avec avertissements |

## Règles à retenir

- Initialiser les variables avant lecture.
- `5 / 2` vaut `2` en arithmétique entière.
- `sizeof` donne une taille en octets.
- Corriger tous les avertissements du compilateur.

## Exemple minimal

```c
#include <stdio.h>

int main(void) {
    int a, b;
    if (scanf("%d %d", &a, &b) != 2) return 1;
    printf("somme = %d\n", a + b);
    return 0;
}
```

## Diagnostic rapide

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Résultat qui change à chaque exécution | variable lue avant initialisation | initialiser ou affecter avant lecture |
| `scanf` échoue ou corrompt la mémoire | `&` oublié | tester le retour et passer `&x` |
| Moyenne affichée en entier | division entière avant conversion | `5.0 / 2` ou cast explicite |
| Avertissement du compilateur | format ou chemin d’exécution incohérent | corriger avant de lancer le programme |

## Erreurs fréquentes

!!! warning "`if (x = 3)`"
    affecte 3 au lieu de comparer.
    Correction : `if (x == 3)`

!!! warning "`scanf("%d", x)`"
    écrit à une adresse invalide.
    Correction : `scanf("%d", &x)`

!!! warning "`double m = 5 / 2;`"
    division entière avant conversion.
    Correction : `5.0 / 2`

## Aller plus loin

- [Fiche 1 — Variables et boucles](../../exercices/fiches/01_Variables_Si_Boucles.md)
- [Glossaire](../../glossaire/index.md)
