# Aide-mémoire — Tableaux et chaînes

Couvre les chapitres 4 et 8 du [cours détaillé](../index.md).<br>
En-têtes : `<string.h>` pour les fonctions de chaîne.

## Syntaxes essentielles

| Syntaxe | Rôle |
|---|---|
| `int t[5];` | tableau de 5 entiers |
| `int m[2][3];` | matrice 2 × 3 |
| `t[i]` | accès à l’indice `i` |
| `char s[16] = "Ada";` | chaîne, capacité 16 |
| `strlen(s)` | nombre d’octets avant `\0` |
| `strcmp(a, b)` | comparaison lexicographique |
| `strcpy(dst, src)` | copie si `dst` est assez grand |

## Règles à retenir

- La capacité d’une chaîne inclut le `\0` final.
- Un tableau passe souvent à une fonction comme pointeur.
- `strlen` compte des octets, pas des caractères UTF-8.
- Vérifier les bornes avant chaque accès.

## Exemple minimal

```c
char dst[16];
if (strlen(src) < sizeof dst) {
    strcpy(dst, src);
}
```

## Diagnostic rapide

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Crash sur `t[n]` | le dernier indice vaut `n - 1` | vérifier la borne avant l’accès |
| `strcmp` toujours faux | `==` compare des adresses | utiliser `strcmp(a, b) == 0` |
| Chaîne tronquée ou `
` visible | `fgets` garde le retour ligne | vérifier `strlen` et retirer `
` |
| `sizeof t` surprenant dans une fonction | le tableau est devenu un pointeur | transmettre `n` séparément |

## Erreurs fréquentes

!!! warning "`t[n]` sur un tableau de `n`"
    hors limites.
    Correction : `t[n - 1]`

!!! warning "`if (s == "Ada")`"
    compare des adresses.
    Correction : `strcmp(s, "Ada") == 0`

!!! warning "`char s[3] = "Ada";`"
    chaîne trop longue pour le tableau : erreur de compilation.
    Correction : `char s[4]`

## Aller plus loin

- [Fiche 1 — ex. 19-20](../../exercices/fiches/01_Variables_Si_Boucles.md)
- [Fiche 2 — ex. 15-17](../../exercices/fiches/02_Fonctions.md)
- [Glossaire](../../glossaire/index.md)
