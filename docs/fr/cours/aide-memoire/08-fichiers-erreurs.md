# Aide-mémoire — Fichiers et erreurs fréquentes

Couvre le chapitre 14 et les annexes du [cours détaillé](../index.md).<br>
En-têtes : `<stdio.h>` pour les flux et `FILE`.

## Syntaxes essentielles

| Syntaxe | Rôle |
|---|---|
| `FILE *f = fopen("in.txt", "r");` | lecture texte |
| `fopen("out.txt", "w")` | écrase ou crée |
| `fopen("log.txt", "a")` | ajout |
| `fgets(line, sizeof line, f)` | lecture d’une ligne |
| `fprintf(f, "%d\n", x)` | écriture formatée |
| `fread` / `fwrite` | binaire |
| `fclose(f)` | fermeture obligatoire |

## Règles à retenir

- Toujours vérifier le résultat de `fopen`.
- Fermer sur tous les chemins de sortie.
- Utiliser `"rb"` / `"wb"` pour le binaire.
- `feof` devient vrai seulement après une lecture échouée.

## Exemple minimal

```c
FILE *f = fopen("in.txt", "r");
if (f == NULL) return 1;
char line[256];
while (fgets(line, sizeof line, f) != NULL) {
    fputs(line, stdout);
}
fclose(f);
```

## Diagnostic rapide

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Dernière ligne traitée deux fois ou ligne vide | `while (!feof(f))` | tester le retour de `fgets` |
| Crash juste après `fopen` | `NULL` non vérifié | tester `f != NULL` avant usage |
| Octets modifiés sur Windows | le mode texte convertit CRLF | utiliser `"rb"` / `"wb"` |
| Écriture partielle ignorée | retour de `fprintf` / `fwrite` non testé | vérifier le retour et `ferror` |

## Erreurs fréquentes

!!! warning "`while (!feof(f))`"
    traite une lecture échouée.
    Correction : `while (fgets(...) != NULL)`

!!! warning "`fopen` sans test"
    déréférencement de `NULL`.
    Correction : tester avant usage

!!! warning "texte lu en mode texte sur Windows alors qu’on veut les octets bruts"
    conversion CRLF.
    Correction : mode `"rb"`

## Aller plus loin

- [Fiche 5 — Fichiers](../../exercices/fiches/05_Fichiers.md)
- [Annexe — checklists](../annexe/index.md)
