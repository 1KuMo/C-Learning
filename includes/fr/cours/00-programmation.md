## 0. Programmer et compiler

Un programme suit généralement ce cycle : comprendre le problème, définir les entrées/sorties, choisir un algorithme, coder, compiler, tester et corriger.


```bash
gcc -std=c11 -Wall -Wextra -Wpedantic -g main.c -o main
./main
```

- `-std=c11` : utiliser C11 pour la compatibilité ; `-std=c23` convient avec un compilateur compatible C23.
- `-Wall -Wextra -Wpedantic` : activer les avertissements utiles.
- `-g` : informations de débogage.
- Si le programme utilise `<math.h>` (par exemple `sqrt`), ajouter `-lm` après le nom du programme : `gcc ... main.c -o main -lm`.

Le premier exemple est un programme complet. Les suivants sont des extraits : ajouter les en-têtes nécessaires (`<stdio.h>`, `<stdlib.h>`, `<stddef.h>`, `<stdint.h>`, `<string.h>`, `<limits.h>`, `<ctype.h>`, `<math.h>`) et placer les instructions dans une fonction.

Un programme minimal :

```c
#include <stdio.h>

int main(void) {
    printf("Hello, world!\n");
    return 0;
}
```

> **Voir aussi** : [Aide-mémoire — Bases et types](aide-memoire/01-bases.md) · [Exercices — fiche 1](../exercices/fiches/01_Variables_Si_Boucles.md).
