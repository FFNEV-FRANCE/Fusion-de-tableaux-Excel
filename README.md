# Fusion de tableaux Excel

Outil web qui fusionne plusieurs fichiers Excel ou CSV en un seul classeur `.xlsx`, en faisant correspondre les colonnes.

Tout s'exécute dans le navigateur : aucun fichier n'est envoyé sur un serveur.

## Fonctionnalités

- Dépôt de plusieurs fichiers `.xlsx`, `.xls`, `.xlsm`, `.ods` ou `.csv`, avec choix des feuilles à inclure.
- Détection automatique de la ligne d'en-tête (une ligne de numéros 1, 2, 3… au-dessus est ignorée), modifiable par feuille.
- Correspondance des colonnes :
  1. par nom, sans tenir compte des accents, de la casse ni des espaces ;
  2. par position, si le fichier a le même nombre de colonnes que le fichier de référence (le premier) ;
  3. sinon, nouvelle colonne.
  Chaque correspondance peut être corrigée à la main (autre colonne, nouvelle colonne, ignorer).
- Colonne « Fichier(s) source » en option.
- Retrait des doublons : lignes strictement identiques, ou même valeur dans une colonne clé.
- Export `.xlsx` avec deux onglets : « Fusion » et « Contrôle » (lignes par fichier, correspondances appliquées, doublons retirés).

## Technologies

HTML, CSS et JavaScript, dans un seul fichier `index.html`. La lecture et l'écriture des fichiers Excel utilisent [SheetJS](https://sheetjs.com/), chargée depuis cdnjs.

## Mise en ligne avec GitHub Pages

1. Créer un dépôt sur GitHub et y déposer `index.html` (et ce `README.md`).
2. Dans le dépôt : **Settings → Pages**.
3. Sous **Build and deployment**, choisir **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
4. Après une ou deux minutes, l'outil est en ligne à l'adresse `https://<utilisateur>.github.io/<nom-du-depot>/`.

## Utilisation en local

Ouvrir `index.html` dans un navigateur suffit (une connexion internet est nécessaire pour charger SheetJS).
