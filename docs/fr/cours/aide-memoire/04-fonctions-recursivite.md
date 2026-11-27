# Aide-mémoire — Fonctions et récursivité

Couvre les chapitres 5-6 du [cours détaillé](../index.md).  
En-têtes : `<stddef.h>` pour `size_t`.

## Syntaxes essentielles

| Syntaxe | Rôle |
|---|---|
| `int f(int x);` | prototype |
| `return valeur;` | retour unique |
| `void minmax(const int t[], size_t n, int *min, int *max);` | paramètres de sortie |
| `if (n == 0) return 0;` | cas de base |
| `static int counter;` | variable à durée de vie statique |

## Règles à retenir

- Les arguments simples sont passés par valeur.
- Le C ne retourne pas de tableau par valeur : écrire dans un tableau de sortie.
- Une récursion doit avoir un cas de base et diminuer vers ce cas.
- `0!` à `20!` tiennent dans un `unsigned long long` 64 bits.

## Exemple minimal

```c
void minmax(const int t[], size_t n, int *min, int *max) {
    if (n == 0) return;
    *min = *max = t[0];
    for (size_t i = 1; i < n; i++) {
        if (t[i] < *min) *min = t[i];
        if (t[i] > *max) *max = t[i];
    }
}
```

## Erreurs fréquentes

!!! warning "Pas de cas de base"
    pile épuisée.
    Correction : ajouter `if (n == 0) return ...;`

!!! warning "`return &local;`"
    adresse d’une variable locale invalide après retour.
    Correction : allouer ou passer un pointeur

!!! warning "Fibonacci récursif naïf"
    coût exponentiel.
    Correction : version itérative

## Aller plus loin

- [Fiche 2 — Fonctions](../../exercices/fiches/02_Fonctions.md)
- [Glossaire — static](../../glossaire/index.md)
