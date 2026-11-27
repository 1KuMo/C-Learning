# Annexes — listes de vérification et exercices complémentaires

[Retour au cours principal](../index.md)

## 15. Checklist : domaines couverts

- [x] Variables, conversions, expressions, I/O, conditions, boucles
- [x] Tableaux 1D/2D, somme, moyenne, min/max, matrice, trace/transposition
- [x] Fonctions, procédures, paramètres de sortie, récursivité
- [x] Pointeurs, pointeurs doubles, `const`, arithmétique, callbacks
- [x] Chaînes, longueur, copie, recherche, tokenisation, manipulation en place
- [x] Allocation, réallocation, libération, tableaux dynamiques
- [x] Structures, tableaux de structures, pointeurs sur structures
- [x] Listes chaînées : opérations, fusion, inversion, cycle
- [x] Recherche, tris, sélection, déduplication
- [x] Fichiers texte et binaires, CSV simple, copie, transformation, statistiques


## 16. Exercices de calcul et de chaînes à connaître

### PGCD, PPCM et nombres premiers

Le PGCD peut se calculer par l'algorithme d'Euclide : tant que `b != 0`, remplacer `(a,b)` par `(b,a%b)`. Le dernier `a` non nul est le PGCD. Le PPCM (si les valeurs sont traitées sans débordement) est `a / pgcd(a,b) * b` ; diviser avant de multiplier réduit le risque de dépassement.

Pour tester la primalité de `n`, traiter les cas `n < 2`, puis essayer les diviseurs tant que `d <= n / d`, en partant de 2 (évite le débordement de multiplication). Le prochain premier consiste à avancer et retester.

### Racines d'un trinôme

Pour `ax² + bx + c = 0`, si `a == 0`, traiter une équation linéaire. Sinon calculer `Δ = b² - 4ac`. `Δ > 0` donne deux racines réelles, `Δ == 0` une racine double, `Δ < 0` aucune racine réelle. Vérifier les divisions et les limites numériques.

### Variance et écart-type

Pour une population de `n` valeurs, la moyenne est `μ = Σxᵢ/n`; la variance population est `Σ(xᵢ-μ)²/n`, et l'écart-type est la racine carrée de la variance. Une formule en deux passes est simple à comprendre. Pour de grandes données ou valeurs très proches, une méthode numérique plus stable peut être préférable.

### Palindrome et inversion de chaîne

Comparer les caractères depuis les deux extrémités en progressant vers le centre. Si l'exercice ignore espaces et casse, normaliser chaque caractère avant comparaison. Pour inverser en place, échanger les caractères aux extrémités jusqu'à ce que les curseurs se croisent; la chaîne doit être modifiable.

[Fiche d'exercices — Calculs et chaînes](../../exercices/fiches/01_Variables_Si_Boucles.md)

## 17. Structures courantes : règles et validations

- **Point / rectangle / cercle / boîte** : calculs géométriques; vérifier dimensions et rayons non négatifs.
- **Complexe** : addition champ par champ; module `sqrt(re*re + im*im)`.
- **Fraction** : dénominateur non nul; normaliser avec PGCD; garder un signe cohérent (par exemple dénominateur positif).
- **Date** : tester année bissextile; valider le nombre de jours du mois; calculer le jour de l'année par somme des mois précédents.
- **Temps** : normaliser secondes/minutes en reportant les dépassements; définir si les heures sont modulo 24.
- **RGB** : chaque canal sur 8 bits est compris entre 0 et 255 (`unsigned char` n'a pas nécessairement 8 bits ; utiliser `uint8_t` si disponible ou valider la plage); conversion en gris doit préciser la formule/approximation utilisée.
- **Polynôme** : évaluer `a*x*x + b*x + c`.
- **Statistiques** : calculer min/max/moyenne/variance en parcourant les données et traiter `n == 0`.
- **Compte bancaire** : vérifier montants positifs, fonds suffisants pour retrait, et succès/échec clairement signalé. Pour de vrais montants monétaires, éviter les calculs naïfs en `double`.

## 18. Matrices et tableaux dynamiques : opérations supplémentaires

La trace d'une matrice carrée est la somme de sa diagonale `A[i][i]`. La transposition échange `A[i][j]` avec `A[j][i]` pour `j > i` dans une matrice carrée en place. Le produit matrice-vecteur calcule chaque ligne par somme des produits. Pour une matrice aplatie, toujours utiliser une formule d'indexation unique et documenter la dimension.

Pour `push_back` sur un tableau dynamique, si la capacité est pleine, augmenter la capacité (souvent par doublement), utiliser `realloc` via un pointeur temporaire, puis ajouter l'élément et mettre à jour la taille. Distinguer `size` (éléments utilisés) de `capacity` (espace réservé).

## 19. Liste de vérification détaillée des exercices

Cette liste regroupe les sujets visibles dans les six PDF d'exercices : affichage et calculs, conversion Celsius/Fahrenheit, maxima, pair/impair, racines, tables, factorielle, Fibonacci, somme de 1 à n, chiffres inversés/compte des chiffres, primalité, PGCD/PPCM, fonctions et récursivité, somme/moyenne/min/max, recherches séquentielle et dichotomique, tris sélection/insertion/bulles/fusion/rapide/comptage/radix/tas, quickselect, déduplication, two-sum, pointeurs et paramètres de sortie, chaînes (longueur/copie/voyelles/espaces/palindrome/inversion/tokenisation), matrices (trace/transposition/produit/indexation aplatie), callbacks et `qsort`, structures (point, rectangle, complexe, fraction, étudiant, temps, date, RGB, polynôme, cercle, matrice, livre, boîte, statistiques, personne, compte), listes (insertion tête/queue, suppression, longueur, inversion, fusion, cycle), fichiers (texte, append, copie binaire, compteurs, motifs, remplacement, fusion triée, CSV, données binaires, structures binaires, découpage, tri/dédoublonnage, comparaison, tail, CRLF/LF, checksum, histogramme octets, reverse et préfixe).

[Pratiquer avec les exercices](../../exercices/index.md)


---

