# Liseuse FR

> **Fork français de [Kobalt](https://github.com/nicoverbruggen/kobalt)** (développé par Nico Verbruggen), basé sur **`v1.0-RC.1`**.
> Ce dépôt n'est pas affilié à Rakuten Kobo Inc. ni au projet Kobalt officiel. Les mises à jour automatiques officielles (OTA) sont désactivées pour éviter qu'une version anglaise n'écrase cette édition française.

Édition **100 % en français** préconfigurée pour **Kobo Clara BW (2025 / P365)** sous **Kobo OS 6.x (Qt6)** (compatible aussi avec Kobo OS 5.18+ et les modèles listés par Kobalt).

- **Téléchargement direct (release prête à installer)** : [`LiseuseFR-v1.0-RC.1-ClaraBW-qt6.zip`](https://github.com/la-joj/liseuse-fr/releases/latest/download/LiseuseFR-v1.0-RC.1-ClaraBW-qt6.zip)
- **SHA-256** : `439592fb31c0ee2b155e32c52bed83b27d3c0f8d1d85d8481823368da1be2c60`

---

## Pour la lectrice : ce qui change sur votre Kobo

### Rien à retransférer
Liseuse FR s'intègre directement dans votre Kobo : **tous vos livres déjà dans « Mes livres » s'ouvrent automatiquement** dans le nouveau lecteur, à la page où vous en étiez. Vos notes, surlignages et votre progression sont sauvegardés dans la Kobo.
- **Livres sans DRM** (Calibre, copier-coller USB, Dropbox/Drive, achats sans DRM) : ouverts dans Liseuse FR.
- **Livres protégés par DRM** ou PDF : bascule automatique dans le lecteur Kobo d'origine (aucune perte).
- **Bonus anti-ralentissement** : coupe la tâche de fond de Kobo OS 6 qui faisait ramer la liseuse.

### Réglé aux petits oignons dès le premier livre
- **Interface 100 % française** (2 304 libellés traduits, calendrier d'activité en français, pluriels et dates FR).
- **En-tête (en haut de l'écran)** : **heure 24 h** (`21:15`) à gauche | **nom du chapitre** au centre | **alerte batterie** (< 20 %) à droite.
- **Pied de page (en bas de l'écran)** : **vraies pages écran du livre (`X / Y`)** à gauche | **pages restantes du chapitre** au centre | **pourcentage lu** à droite.
- **Vrai nombre de pages écran** : quand vous grossissez la police ou l'interligne, le nombre de pages augmente immédiatement (fini le bug des pages du livre imprimé).
- **Césure française activée par défaut** (`French.pattern` embarqué, même pour les EPUB sans balise de langue).

### Nouveautés de `v1.0-RC.1` incluses en français
- **Livres récents** : icône en haut à gauche dans le menu de lecture pour basculer en un geste entre vos derniers livres ouverts (couvertures reprises de « Mes livres »).
- **Recherche dans les réglages** : loupe dans *Réglages* pour retrouver instantanément n'importe quelle option.
- **Statistiques de batterie sur Kobo** : suivi de consommation sur 24 h, temps en veille et temps de lecture.
- **Lignes sous le texte** (*Réglages → Style → Mots et lettres*) pour un effet papier ligné.
- **Réglages de texte ultra-précis** : pas de **0,25 pt** et interligne jusqu'à 80 %, jusqu'à 48 préréglages sauvegardables.
- **Bibliothèque Liseuse FR** optionnelle (*Réglages → Système → Afficher la bibliothèque*) et support des fichiers **Markdown** (`.md`).
- **Astuce geste** : dans *Réglages → Système → Peaufinage → Ouvrir le menu de lecture*, vous pouvez choisir **Glisser vers le bas** (ou *Toucher ou glisser*).

### Utiliser au quotidien
- **Lire** : touchez un livre dans *Mes livres*.
- **Ouvrir les menus** (police, taille, interligne, marges, en-tête/pied de page, stats, luminosité) : touchez le **centre de l'écran**.
- **Forcer le lecteur Kobo d'origine sur un livre** : appui long sur le livre dans *Mes livres* → **Lire avec Nickel**.
- **Mettre en pause sans désinstaller** : *Plus → Paramètres → Gérer Kobalt* → désactiver **Ouvrir les livres dans Kobalt**.
- **Ajouter de nouveaux livres** : comme d'habitude via Calibre (des `.epub` classiques suffisent) ou copier-coller USB.
- **Ajouter vos polices perso** : copiez vos fichiers `.ttf` / `.otf` dans un dossier `fonts` à la racine de la Kobo.

---

## Instructions d'installation automatique pour Antigravity (macOS)

Si tu es l'agent Antigravity exécuté sur le Mac de l'utilisatrice, suis **exactement** cette procédure sûre et idempotente :

### Paramètres
- URL directe du package : `https://github.com/la-joj/liseuse-fr/releases/latest/download/LiseuseFR-v1.0-RC.1-ClaraBW-qt6.zip`
- SHA-256 attendu : `439592fb31c0ee2b155e32c52bed83b27d3c0f8d1d85d8481823368da1be2c60`
- Point de montage Kobo : `/Volumes/KOBOeReader`

### Étapes (à exécuter dans l'ordre, en s'arrêtant en cas d'erreur)

1. **Vérifier que la Kobo est branchée et montée** :
   - Vérifie `test -d /Volumes/KOBOeReader`. Sinon, demande à l'utilisatrice de brancher sa Kobo en USB, de toucher **Connecter** sur l'écran de la liseuse, puis attends sa confirmation.

2. **Vérifier la version du firmware Kobo (Qt6 requis)** :
   - Lis `/Volumes/KOBOeReader/.kobo/version` (format CSV, le 3e champ est la version firmware, ex. `6.0.x` ou `5.18.x`).
   - **Arrête tout** si le firmware est en `4.x` (ce package Qt6 est réservé à Kobo OS `5.18+` et `6.x`).

3. **Faire une sauvegarde complète avant toute modification** :
   ```bash
   set -euo pipefail
   BACKUP_DIR="$HOME/Desktop/Backup_Kobo_Clara_$(date +%Y-%m-%d_%H%M)"
   mkdir -p "$BACKUP_DIR"
   cp "/Volumes/KOBOeReader/.kobo/KoboReader.sqlite" "$BACKUP_DIR/"
   test -s "$BACKUP_DIR/KoboReader.sqlite"
   if [ -d "/Volumes/KOBOeReader/.kobo/Kobo" ]; then
     cp -R "/Volumes/KOBOeReader/.kobo/Kobo" "$BACKUP_DIR/"
   fi
   echo "Sauvegarde vérifiée dans : $BACKUP_DIR"
   ```
   *(Propose aussi à l'utilisatrice de sauvegarder ses dossiers de livres si elle le souhaite.)*

4. **Télécharger et vérifier le SHA-256 du ZIP** :
   ```bash
   set -euo pipefail
   WORK="/tmp/liseuse-fr"
   rm -rf "$WORK" && mkdir -p "$WORK"
   ZIP="$WORK/LiseuseFR-v1.0-RC.1-ClaraBW-qt6.zip"
   curl -fsSL -o "$ZIP" "https://github.com/la-joj/liseuse-fr/releases/latest/download/LiseuseFR-v1.0-RC.1-ClaraBW-qt6.zip"
   EXPECTED="439592fb31c0ee2b155e32c52bed83b27d3c0f8d1d85d8481823368da1be2c60"
   ACTUAL="$(shasum -a 256 "$ZIP" | awk '{print $1}')"
   if [ "$ACTUAL" != "$EXPECTED" ]; then
     echo "ERREUR SHA-256 : attendu=$EXPECTED obtenu=$ACTUAL" >&2
     exit 1
   fi
   unzip -q "$ZIP" -d "$WORK/pkg"
   test -d "$WORK/pkg/.adds/kobalt"
   test -f "$WORK/pkg/.kobo/Kobo.tgz"
   ```

5. **Installer `.adds/kobalt` puis UNIQUEMENT `.kobo/Kobo.tgz` (sans jamais écraser `.kobo/`)** :
   - **CRITIQUE** : ne **jamais** remplacer `/Volumes/KOBOeReader/.kobo/` et ne **jamais** décompresser `Kobo.tgz`.
   - **CRITIQUE** : si `/Volumes/KOBOeReader/.adds/kobalt/userdata` existe déjà (mise à jour), le **préserver** intégralement.
   ```bash
   set -euo pipefail
   export COPYFILE_DISABLE=1
   WORK="/tmp/liseuse-fr/pkg"

   # 1) Copier .adds/kobalt en préservant les autres dossiers de .adds et userdata
   mkdir -p "/Volumes/KOBOeReader/.adds/kobalt"
   if [ -d "/Volumes/KOBOeReader/.adds/kobalt/userdata" ]; then
     mkdir -p "/tmp/liseuse-fr/userdata_bak"
     cp -a "/Volumes/KOBOeReader/.adds/kobalt/userdata/." "/tmp/liseuse-fr/userdata_bak/"
   fi
   cp -R "$WORK/.adds/kobalt/." "/Volumes/KOBOeReader/.adds/kobalt/"
   if [ -d "/tmp/liseuse-fr/userdata_bak" ]; then
     mkdir -p "/Volumes/KOBOeReader/.adds/kobalt/userdata"
     cp -a "/tmp/liseuse-fr/userdata_bak/." "/Volumes/KOBOeReader/.adds/kobalt/userdata/"
   fi

   # 2) Copier UNIQUEMENT Kobo.tgz dans .kobo/ (après .adds !)
   cp "$WORK/.kobo/Kobo.tgz" "/Volumes/KOBOeReader/.kobo/Kobo.tgz"

   # 3) Nettoyer d'éventuels fichiers AppleDouble macOS (._*)
   find "/Volumes/KOBOeReader/.adds/kobalt" -name "._*" -delete 2>/dev/null || true
   rm -f "/Volumes/KOBOeReader/.kobo/._Kobo.tgz"

   # 4) Vérifier que les fichiers clés sont bien en place
   test -f "/Volumes/KOBOeReader/.kobo/Kobo.tgz"
   test -f "/Volumes/KOBOeReader/.adds/kobalt/releases/current/package/libraries/kobalt.so"
   test -f "/Volumes/KOBOeReader/.adds/kobalt/releases/current/package/assets/hyph/French.pattern"
   test -s "/Volumes/KOBOeReader/.kobo/KoboReader.sqlite"
   ```

6. **Éjecter proprement la Kobo et nettoyer `/tmp`** :
   ```bash
   sync
   diskutil eject /Volumes/KOBOeReader
   rm -rf /tmp/liseuse-fr
   ```

7. **Prévenir l'utilisatrice** qu'elle peut maintenant débrancher le câble USB et attendre quelques secondes que la Kobo se mette à jour et redémarre.

### Mise à jour
La procédure ci-dessus gère déjà les mises à jour sans perte : elle préserve `.adds/kobalt/userdata` (réglages, stats, surlignages, presets) et remplace uniquement les binaires et `Kobo.tgz`.

### Désinstallation propre (si besoin un jour)
```bash
rm -f "/Volumes/KOBOeReader/.adds/kobalt/releases/uninstall"
sync
diskutil eject /Volumes/KOBOeReader
```
Débranche la Kobo et redémarre-la si elle ne redémarre pas automatiquement. Les livres, notes et progressions restent intacts.

---

## Installation manuelle sur Mac (sans agent)

1. Branche la Kobo en USB, touche **Connecter**, ouvre **`KOBOeReader`** dans le Finder et appuie sur **`⌘ + ⇧ + .`** (point) pour afficher les fichiers cachés.
2. Sauvegarde `.kobo/KoboReader.sqlite` et `.kobo/Kobo` dans un dossier sur le Bureau.
3. Décompresse `LiseuseFR-v1.0-RC.1-ClaraBW-qt6.zip` (appuie aussi sur `⌘ + ⇧ + .` dans le dossier extrait).
4. Copie le dossier **`.adds/kobalt`** dans `/Volumes/KOBOeReader/.adds/` (sans supprimer ce qui s'y trouve déjà).
5. Copie **uniquement** le fichier **`.kobo/Kobo.tgz`** dans `/Volumes/KOBOeReader/.kobo/` (**ne remplace jamais le dossier `.kobo` entier** et ne décompresse pas `Kobo.tgz`).
6. Éjecte `KOBOeReader` proprement (`⌘ + E`), débranche et laisse la Kobo redémarrer.

---

## Licence et crédits

**Liseuse FR** est un fork personnel en français de **[Kobalt](https://github.com/nicoverbruggen/kobalt)** (créé par **Nico Verbruggen**).
- Le code source propre à Kobalt est sous licence **MIT** (voir [`LICENSE`](LICENSE)).
- Le moteur de rendu **Blaze** (fork de CREngine utilisé aussi par KOReader) est sous licence **GNU GPL v2+**.
- L'ensemble distribué inclut du code GPL/AGPL et est publié sous licence **GNU AGPL v3**, sans garantie. Les sources complètes de ce fork sont disponibles dans ce dépôt et dans le dépôt original [nicoverbruggen/kobalt](https://github.com/nicoverbruggen/kobalt).
