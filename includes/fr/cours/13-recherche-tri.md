## 13. Recherche et tri

### Recherches
- Séquentielle : parcourir chaque élément, `O(n)`.
- Dichotomique : tableau trié requis; réduire l'intervalle à chaque étape, `O(log n)`.
- Min/max : un seul parcours, `O(n)`.
- Two-sum par deux pointeurs : sur tableau trié, déplacer gauche/droite selon la somme.

### Tris de base
- Sélection : choisir le minimum de la partie non triée, `O(n²)`.
- Insertion : insérer chaque élément dans le préfixe trié, `O(n²)` au pire, stable.
- Bulles : échanges adjacents; arrêt anticipé si aucune permutation, `O(n²)` au pire.

Trace de recherche dichotomique sur `[1, 3, 5, 7, 9, 11]`, avec `x = 9` :

| Étape | `lo` | `hi` | `mid` | `a[mid]` | Décision |
|---:|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 3 | 7 | `lo = 4` |
| 2 | 4 | 6 | 5 | 11 | `hi = 5` |
| 3 | 4 | 5 | 4 | 9 | trouvé |

Le milieu est calculé avec `lo + (hi - lo) / 2` pour éviter le débordement de `lo + hi`.

Trace de fusion de `[4, 1, 3, 2]` : `[4,1]` et `[3,2]` deviennent `[1,4]` et `[2,3]`, puis la fusion donne `[1,2,3,4]`. La profondeur de division est logarithmique, chaque fusion traite linéairement les éléments.

Les exercices 8-20 de la [fiche 6](../exercices/fiches/06_Tri-Recherche-Listes.md) supposent les méthodes ci-dessous ; lire d’abord [Aller plus loin, §§3-7](../aller-plus-loin/index.md#3-choisir-un-tri).

### Tris avancés vus dans le périmètre
- Merge sort : diviser, trier, fusionner; `O(n log n)`, stable, mémoire auxiliaire.
- Quicksort : partitionner autour d'un pivot; moyenne `O(n log n)`, pire `O(n²)`.
- Counting sort : adapté à une plage entière limitée `[0,k]`; `O(n+k)`.
- Radix LSD : traiter les chiffres de droite à gauche avec un tri stable; adapté aux entiers non négatifs dans sa forme simple.
- Heap sort : construire un tas max, extraire; `O(n log n)`, en place, non stable.
- Quickselect : partitionner pour trouver le k-ième élément, sans trier tout le tableau.
- Déduplication : compacter les valeurs uniques d'un tableau trié en place.

[Fiche d'exercices — Tri et recherche](../exercices/fiches/06_Tri-Recherche-Listes.md)

> **Voir aussi** : [Aide-mémoire — Listes, recherche et tri](aide-memoire/07-listes-tri-recherche.md).
