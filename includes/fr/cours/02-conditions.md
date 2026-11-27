## 2. Conditions et boucles

```c
if (x < 0) { /* ... */ }
else if (x == 0) { /* ... */ }
else { /* ... */ }
```

`switch` convient à une sélection parmi des valeurs discrètes; chaque `case` se termine généralement par `break`.

```c
for (int i = 0; i < n; ++i) { /* répétition connue */ }
while (condition) { /* répéter tant que vrai */ }
do { /* corps exécuté au moins une fois */ } while (condition);
```
`break` quitte la boucle ou le switch courant; `continue` passe à l'itération suivante. Vérifier les conditions d'arrêt pour éviter les boucles infinies.

[Fiche d'exercices — Variables, conditions et boucles](../exercices/fiches/01_Variables_Si_Boucles.md)

> **Voir aussi** : [Aide-mémoire — Conditions et boucles](aide-memoire/02-controle.md).
