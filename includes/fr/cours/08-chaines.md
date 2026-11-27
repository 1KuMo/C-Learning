## 8. Chaînes de caractères

Une chaîne C est un tableau de `char` terminé par `\0`. Sa capacité doit inclure ce caractère terminal.

```c
char name[16] = "Ada";
```
`strlen` compte les octets avant `\0` (pas les caractères Unicode en UTF-8) (sans compter le terminateur). `strcmp` compare lexicographiquement; `strcpy` copie mais exige que la destination soit assez grande; `strcat` ajoute et exige aussi une capacité suffisante. Préférer des opérations dont la taille est contrôlée, et vérifier les retours des fonctions d'entrée.

Pour lire une ligne :
```c
char line[128];
if (fgets(line, sizeof line, stdin) != NULL) { /* traiter */ }
```
Attention : `fgets` peut conserver le `\n`; la ligne peut être tronquée si le tampon est trop petit. Les chaînes manipulées en place peuvent utiliser deux pointeurs : lecture et écriture, avec l’écriture toujours à une position ≤ lecture.

Retirer le `\n` conservé demande de vérifier ce qui a réellement été lu :

```c
#include <string.h>

char line[128];
if (fgets(line, sizeof line, stdin) != NULL) {
    size_t len = strlen(line);
    if (len > 0 && line[len - 1] == '\n') line[len - 1] = '\0';
    else if (len == sizeof line - 1 && line[len - 1] != '\n') {
        /* ligne trop longue : le reste reste dans le flux. */
    }
}
```

> **Voir aussi** : [Aide-mémoire — Tableaux et chaînes](aide-memoire/03-tableaux-chaines.md) · [Exercices — fiche 2](../exercices/fiches/02_Fonctions.md).
