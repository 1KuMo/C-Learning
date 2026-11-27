## 10. Structures et `typedef`

Une structure regroupe des champs de types différents.

```c
typedef struct {
    char name[32];
    double grade;
} Student;
Student s = {"Sam", 15.5};
```
Accéder aux champs avec `s.grade`; via un pointeur, utiliser `p->grade` (équivalent à `(*p).grade`). Les structures peuvent être passées par valeur ou par adresse. Utiliser un pointeur quand la fonction doit modifier l'objet ou éviter une copie.

Structures courantes en exercices : point, rectangle, complexe, fraction, date, temps, étudiant, livre, compte, statistiques. Vérifier les invariants (ex. dénominateur non nul pour une fraction, solde et montants cohérents).

[Fiche d'exercices — Structures](../exercices/fiches/04_Fonctions-Structures.md)

> **Voir aussi** : [Aide-mémoire — Structures et callbacks](aide-memoire/06-structures-callbacks.md).
