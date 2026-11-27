# Aide-mémoire — Conditions et boucles

Couvre les chapitres 2-3 du [cours détaillé](../index.md).<br>
En-têtes : `<stddef.h>` pour `size_t`.

## Syntaxes essentielles

| Syntaxe | Rôle |
|---|---|
| `if (cond) { ... } else { ... }` | branchement |
| `switch (x) { case 1: ...; break; }` | choix discret |
| `while (cond) { ... }` | boucle avant test |
| `do { ... } while (cond);` | boucle après test |
| `for (int i = 0; i < n; i++)` | boucle avec compteur |
| `break` / `continue` | sortie / passage à l’itération suivante |

## Règles à retenir

- Toujours faire progresser la condition d’une boucle `while`.
- Un tableau de `n` éléments s’indexe de `0` à `n - 1`.
- Accorder les accolades, même pour une seule instruction.
- Accumuler dans une variable initialisée à zéro.

## Exemple minimal

```c
int sum = 0;
for (size_t i = 1; i <= n; i++) {
    sum += i;
}
```

## Diagnostic rapide

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Boucle infinie | la condition ne progresse pas | mettre à jour `i` dans le corps |
| Dernier élément manqué ou dépassement | `i < n` et `i <= n` confondus | tracer `i` pour `0`, `n - 1` et `n` |
| Branche `else` jamais atteinte | `=` au lieu de `==`, ou condition inversée | relire la condition à voix haute |
| `switch` continue dans le cas suivant | `break` oublié | ajouter `break` ou documenter le passage |

## Erreurs fréquentes

!!! warning "`for (i = 0; i <= n; i++) t[i]`"
    dépassement d’indice.
    Correction : `i < n`

!!! warning "`while (i < n) { s += t[i]; }`"
    `i` n’augmente jamais : boucle infinie.
    Correction : `i++` dans le corps

!!! warning "`if (n = 0)`"
    affectation au lieu de comparaison.
    Correction : `if (n == 0)`

## Aller plus loin

- [Fiche 1 — Variables et boucles](../../exercices/fiches/01_Variables_Si_Boucles.md)
- [Cours — chapitre 2](../index.md#2-conditions-et-boucles)
