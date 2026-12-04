# Souk Dubaï : liste et prix

Petite application pour le téléphone, à utiliser dans les souks de Dubaï :

- **Liste d'achats** préremplie : 7 parures, toutes les tenues des deux familles, les parfums et les écrins.
- **Verdict instantané** sur chaque prix annoncé : *Très bonne affaire*, *Bon prix*, *Négocie* (avec le prix à proposer) ou *Trop cher*.
- **Or** : vous entrez le poids, les carats et le prix annoncé. L'application calcule la valeur du métal au cours du jour et le pourcentage de façon, puis vous dit quoi proposer. Elle signale aussi si la pièce reste sous 1 000 € (franchise pour Mayotte).
- **Convertisseur AED ↔ €** et tableau des montants courants.
- **Suivi du budget** : ce qui est dépensé et ce qui reste, pour l'or, les tenues et l'argent emporté à Dubaï.
- Fonctionne **hors connexion** une fois ouverte une première fois.

Aucune compilation n'est nécessaire : ce sont des fichiers web (HTML, JavaScript), publiés gratuitement par GitHub Pages.

## Mettre l'application en ligne avec GitHub

1. Créez un dépôt sur GitHub (par exemple `souk-dubai`). Il peut être privé ou public, mais GitHub Pages sur un dépôt privé demande un compte payant.
2. Envoyez le contenu de ce dossier `souk-app` dans le dépôt, sur la branche `main` :
   ```
   cd souk-app
   git init
   git add .
   git commit -m "Application souk Dubaï"
   git branch -M main
   git remote add origin https://github.com/VOTRE-COMPTE/souk-dubai.git
   git push -u origin main
   ```
3. Sur GitHub : **Settings > Pages > Build and deployment > Source : GitHub Actions**.
4. Le workflow `.github/workflows/pages.yml` publie le site à chaque envoi. Après une minute, l'adresse apparaît dans l'onglet **Actions** ou dans **Settings > Pages** (du type `https://votre-compte.github.io/souk-dubai/`).

## L'installer sur le téléphone

1. Ouvrez l'adresse sur le téléphone, **avant le départ**, avec une connexion.
2. Ajoutez-la à l'écran d'accueil :
   - **Android (Chrome)** : menu ⋮ > *Ajouter à l'écran d'accueil* ou *Installer l'application*.
   - **iPhone (Safari)** : bouton Partager > *Sur l'écran d'accueil*.
3. Ouvrez-la une fois depuis l'icône : elle sera ensuite disponible même sans réseau.

Faites-le sur les deux téléphones.

## Utilisation sur place

1. **Chaque matin**, dans *Réglages*, mettez à jour le cours du gramme affiché sur les écrans du Gold Souk, et le taux de change si besoin.
2. **Lundi, après le repérage**, ajustez les repères de prix des tenues (*Modifier* sur chaque article) : les valeurs de départ sont des estimations.
3. En boutique, tapez le prix annoncé : le verdict s'affiche tout de suite.
4. Quand vous achetez, appuyez sur **Acheté à ce prix** (ou corrigez le *Prix final payé* dans *Modifier*). Les compteurs en haut se mettent à jour.

## Valeurs de départ (modifiables dans Réglages)

| Réglage | Valeur |
| --- | --- |
| Change | 1 € = 4,20 AED |
| Cours 22K / 18K | 406 / 333,75 AED le gramme (1er décembre 2026) |
| Budget or | 15 040 € |
| Budget tenues, parfums, autres | 3 000 € |
| Argent pour Dubaï | 19 000 € (8 000 € espèces + 11 000 € Revolut) |
| Façon de l'or | très bonne affaire ≤ 10 %, bon prix ≤ 14 %, négociable ≤ 20 % |

Pour les tenues : sous le repère bas, *Très bonne affaire*. Jusqu'au repère haut, *Bon prix*. Jusqu'à 40 % au-dessus, *Négocie*. Au-delà, *Trop cher*.

## Sauvegarde

Les données sont enregistrées **dans le navigateur du téléphone**. Elles ne sont pas partagées entre les deux téléphones.

- *Réglages > Exporter* crée un fichier de sauvegarde. Envoyez-le à l'autre voyageur, qui l'ouvre avec *Importer*.
- Effacer les données du navigateur efface la liste : exportez de temps en temps.
- Le fichier `.gitignore` évite d'envoyer vos sauvegardes `.json` sur GitHub.

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | Toute l'application (interface, calculs, sauvegarde) |
| `manifest.webmanifest`, `icon.svg` | Installation sur l'écran d'accueil |
| `sw.js` | Fonctionnement hors connexion |
| `.github/workflows/pages.yml` | Publication automatique sur GitHub Pages |

Les verdicts sont des aides à la négociation, pas des prix garantis.
