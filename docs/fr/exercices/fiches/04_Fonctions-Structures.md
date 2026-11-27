# Structures, fonctions & procédures (Algo + C)

> **Prérequis du cours** : [4. Tableaux](../../cours/index.md#4-tableaux) · [5. Fonctions et procédures](../../cours/index.md#5-fonctions-et-procedures) · [10. Structures et typedef](../../cours/index.md#10-structures-et-typedef) · [11. Callbacks et qsort](../../cours/index.md#11-fonctions-de-bibliotheque-callbacks-et-qsort) · [12. Listes chaînées](../../cours/index.md#12-listes-chainees).
> Annexe : [§17 Structures et validations](../../cours/annexe/index.md#17-structures-courantes-regles-et-validations).
> **Aide-mémoire** : [Structures et callbacks](../../cours/aide-memoire/06-structures-callbacks.md) · [Listes, recherche et tri](../../cours/aide-memoire/07-listes-tri-recherche.md).

> Énoncés sans corrigé fourni. [PDF source](04_Fonctions-Structures.pdf) : mêmes énoncés, conservé comme référence.

## Exercice 1 — Point 2D et distance à l’origine

Énoncé. Définir `typedef struct {double x,y;} Point;` et écrire double `dist0(Point p)`.

## Exercice 2 — Translation d’un point (procédure)

Énoncé. Procédure `translater(Point* p, dx, dy)` qui modifie p.

## Exercice 3 — Rectangle : aire et périmètre

Énoncé. `typedef struct {double L,l;} Rect;` Fonctions `aire(r)`, `peri(r)`.

## Exercice 4 — Complexes : addition et module

Énoncé. `typedef struct {double re,im;} Cx;` `add(a,b)`, `module(a)`.

## Exercice 5 — Fraction : normaliser et additionner

Énoncé. `typedef struct {int num,den;} Frac;` pgcd, normalize, addf.

## Exercice 6 — Étudiant : init et affichage

Énoncé. `typedef struct {char nom[32]; double note;} Etu;` init, affiche.

## Exercice 7 — Meilleur étudiant (retour pointeur)

Énoncé. Retourner l’adresse de l’étudiant de note max `best(E,n)`.

## Exercice 8 — Tri d’étudiants par note (procédure)

Énoncé. `sort_note(E,n)` (bulle) croissant.

## Exercice 9 — Temps hh :mm :ss : normaliser et ajouter des secondes

Énoncé. `typedef struct {int h,m,s;} Time;` norm, addsec.

## Exercice 10 — Date : bissextile et jour de l’année

Énoncé. `typedef struct {int j,m,a;} Date;` isLeap, dayOfYear.

## Exercice 11 — RGB → niveaux de gris

Énoncé. `typedef struct {uint8_t r,g,b;} RGB;` toGray. Préciser la formule, par exemple `0.299R + 0.587G + 0.114B` (arrondi à préciser).

## Exercice 12 — Polynôme du second degré : évaluation

Énoncé. `typedef struct {double a,b,c;} Poly2;` `eval(p,x)`.

## Exercice 13 — Cercle : surface et appartenance d’un point

Énoncé. `typedef struct {Point c; double r;} Cercle;` aire, contient.

## Exercice 14 — Matrice 2×2 et produit matrice–vecteur

Énoncé. `typedef struct {double a11,a12,a21,a22;} Mat2;` `mul(Mat2,Point)`.

## Exercice 15 — Livre : recherche par auteur

Énoncé. `typedef struct {char titre[64], auteur[48]; int an;} Livre;` findByAuthor.

## Exercice 16 — Boîte 3D : volume et emboîtement

Énoncé. `typedef struct {double L,l,h;} Box;` volume, `can_nest(a,b)` (a dans b sans rotation).

## Exercice 17 — Statistiques : min, max, moyenne, variance

Énoncé. `typedef struct {double min,max,moy,var;} Stats;` `compute(T,n)`.

## Exercice 18 — Liste chaînée : insertion en tête et comptage

Énoncé. `typedef struct Node {int v; struct Node* next;} Node;` push_front, length.

## Exercice 19 — Personne avec date de naissance : âge

Énoncé. `typedef struct {char nom[32]; Date dn;} Person;` fonction `age(Person p, Date ref)`.

## Exercice 20 — Compte bancaire : dépôt/retrait sécurisés

Énoncé. `typedef struct {int id; double solde;} Compte;` depot, retrait (renvoie succès/échec). Pour de l’argent réel, utiliser une unité entière plutôt que `double`.
