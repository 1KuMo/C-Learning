## 14. Fichiers

Les flux standard : `stdin`, `stdout`, `stderr`. Un fichier se manipule avec `FILE *` et `fopen`.

```c
FILE *f = fopen("data.txt", "r");
if (f == NULL) { perror("data.txt"); return 1; }
char line[256];
while (fgets(line, sizeof line, f) != NULL) {
    fputs(line, stdout);
}
if (ferror(f)) { perror("lecture"); }
if (fclose(f) != 0) { /* gérer erreur */ }
```

La boucle teste le résultat de la lecture, pas `feof` avant la lecture. `feof(f)` ne devient vrai qu’après une lecture qui a échoué ; `ferror(f)` distingue une vraie erreur de la fin normale du fichier.
Modes : `r` lecture, `w` écriture/écrasement, `a` ajout; suffixe `b` pour binaire (`rb`, `wb`, etc.); `+` pour lecture/écriture. Vérifier chaque ouverture, lecture, écriture et fermeture.

- Texte : `fgets`, `fprintf`, `fputs`, `fgetc`.
- Binaire : `fread`, `fwrite`; ces opérations transfèrent des octets, pas un format portable universel pour structures (padding, endianness, tailles des types).
- Copier : boucle de lecture avec tampon puis écriture.
- CSV simple : parser une ligne et convertir en vérifiant les erreurs; CSV réel peut contenir guillemets et séparateurs échappés, donc un simple `strtok` ne gère pas tout.
- `fseek`, `ftell` : déplacement et position dans les fichiers, sous réserve du mode et du type de fichier.
- Gestion d'erreurs : vérifier `ferror`, `feof` dans la bonne logique, et les retours des fonctions.

[Fiche d'exercices — Fichiers](../exercices/fiches/05_Fichiers.md)

!!! warning "Erreur fréquente — `feof`"
    `while (!feof(f))` traite une lecture échouée. Utilisez `while (fgets(line, sizeof line, f) != NULL)` et vérifiez le résultat de `fopen`.

> **Voir aussi** : [Aide-mémoire — Fichiers et erreurs](aide-memoire/08-fichiers-erreurs.md).
