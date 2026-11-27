# Glossaire C

Définitions courtes, exemples et liens vers le cours détaillé. Quelques termes en texte courant apparaissent aussi en survol dans le cours.

??? note "char"
    **Définition.** Type entier d’au moins 8 bits, utilisé pour les caractères et les octets.

    ```c
    char c = 'A';
    ```

    Voir : [1. Variables, types et expressions](../cours/index.md#1-variables-types-et-expressions).


??? note "tableau"
    **Définition.** Suite contiguë d’éléments du même type ; les indices vont de 0 à n-1.

    ```c
    int t[3] = {10, 20, 30};
    int x = t[1];
    ```

    Voir : [4. Tableaux](../cours/index.md#4-tableaux).


??? note "pointeur"
    **Définition.** Variable qui contient l’adresse mémoire d’une autre variable.

    ```c
    int x = 5;
    int *p = &x;
    ```

    Voir : [7. Pointeurs et adresses](../cours/index.md#7-pointeurs-et-adresses).


??? note "malloc"
    **Définition.** Alloue un bloc sur le tas et retourne son adresse, ou NULL en cas d’échec.

    ```c
    int *t = malloc(3 * sizeof *t);
    if (t != NULL) { /* utiliser */ }
    free(t);
    ```

    Voir : [9. Allocation dynamique](../cours/index.md#9-allocation-dynamique).


??? note "realloc"
    **Définition.** Redimensionne un bloc alloué ; utilisez un pointeur temporaire et traitez la taille nulle.

    ```c
    if (n == 0) { free(t); t = NULL; }
    else {
        int *tmp = realloc(t, n * sizeof *t);
        if (tmp != NULL) t = tmp;
    }
    ```

    Voir : [9. Allocation dynamique](../cours/index.md#9-allocation-dynamique).


??? note "NULL"
    **Définition.** Pointeur nul : valeur sentinel qui ne désigne aucun objet valide.

    ```c
    int *p = NULL;
    if (p != NULL) { /* ... */ }
    ```

    Voir : [7. Pointeurs et adresses](../cours/index.md#7-pointeurs-et-adresses).


??? note "sizeof"
    **Définition.** Opérateur qui donne la taille en octets d’un type ou d’une expression.

    ```c
    size_t n = sizeof *t;
    ```

    Voir : [9. Allocation dynamique](../cours/index.md#9-allocation-dynamique).


??? note "static"
    **Définition.** Donne une durée de vie statique à une variable locale ou une portée limitée au fichier.

    ```c
    static int counter = 0;
    ```

    Voir : [5. Fonctions et procédures](../cours/index.md#5-fonctions-et-procedures).


??? note "cas de base"
    **Définition.** Cas le plus petit d’un problème récursif, résolu directement sans nouvel appel ; il rend la récursion terminable.

    ```c
    if (n <= 1) return 1;  /* cas de base de la factorielle */
    ```

    Voir : [6. Récursivité, §6.2](../cours/index.md#62-cas-de-base-et-cas-limites).


??? note "pile d'appels"
    **Définition.** Zone de mémoire qui réserve, pour chaque appel de fonction, ses paramètres, ses variables locales et son adresse de retour.

    ```text
    factorial(4) attend factorial(3), qui attend factorial(2)...
    ```

    Voir : [6. Récursivité, §6.4](../cours/index.md#64-pile-dappels-descente-et-retour).


??? note "struct"
    **Définition.** Type composé qui regroupe plusieurs champs sous un même nom.

    ```c
    typedef struct { int x; int y; } Point;
    Point p = {1, 2};
    ```

    Voir : [10. Structures et typedef](../cours/index.md#10-structures-et-typedef).
