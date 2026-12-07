# 📚 MOHAMED PDF VAULT

![Version](https://img.shields.io/badge/version-1.2-9b7cf6) ![GitHub Pages](https://img.shields.io/badge/GitHub-Pages-24292f) ![Stockage](https://img.shields.io/badge/stockage-local-22a06b)

**Ma bibliothèque numérique personnelle.** Un gestionnaire de PDF moderne, conçu pour organiser, retrouver et consulter mes documents locaux depuis une interface web sombre et minimaliste.

## ✨ Fonctionnalités

- Connexion à un dossier local et détection des PDF dans ses sous-dossiers.
- Lecteur PDF intégré et ouverture dans un onglet séparé.
- Catégories et sous-catégories à plusieurs niveaux : création, renommage et suppression.
- Classement manuel, favoris, titres personnalisés, tags et notes.
- Recherche par nom, catégorie, tags et notes.
- Tri par nom, date de modification ou taille.
- Compteurs de documents et filtre des PDF non classés.
- Export et restauration du classement au format JSON.
- Mémorisation du dossier sur les navigateurs compatibles.
- Panneau des catégories réglable et mémorisé.

## 🚀 Installation sur GitHub Pages

1. Créer un dépôt GitHub, par exemple `mohamed-pdf-vault`.
2. Déposer `index.html` et `README.md` à la racine du dépôt.
3. Ouvrir **Settings → Pages**.
4. Choisir **Deploy from a branch**, puis **main** et **/ (root)**.
5. Cliquer sur **Save** et attendre le déploiement.
6. Ouvrir l'adresse fournie par GitHub Pages avec Chrome ou Edge.

Aucun serveur, framework, installation de dépendances ou abonnement supplémentaire n'est nécessaire pour un dépôt public hébergé gratuitement sur GitHub Pages.

## 📂 Utilisation

Cliquer sur **Connecter un dossier**, sélectionner le dossier contenant les PDF et autoriser la lecture. Utiliser **Actualiser** pour détecter les nouveaux documents. Le navigateur peut demander une nouvelle autorisation.

### Organiser les documents

- **+ Catégorie** : créer une catégorie principale.
- **+** : ajouter une sous-catégorie.
- **✎** : renommer une catégorie.
- **×** : supprimer une branche et remettre ses documents dans les non classés.
- **Classer** : modifier les informations d'un PDF et choisir sa catégorie.
- **★** : ajouter ou retirer un favori.

Les catégories sont virtuelles : elles ne déplacent, ne renomment et ne suppriment aucun fichier original.

## 🔒 Confidentialité et sauvegardes

Les PDF restent sur l'ordinateur. Seul le code du site doit être envoyé sur GitHub. L'application utilise un accès en lecture seule et ne transmet pas les documents à un serveur externe.

Le classement est enregistré dans le navigateur, pour l'adresse du site utilisée. Cliquer régulièrement sur **Exporter** pour conserver une copie JSON, puis sur **Importer sauvegarde** pour la restaurer. L'import remplace le classement actuel après confirmation.

**Important :** le JSON ne contient pas les PDF eux-mêmes. Sauvegarder les documents séparément. Effacer les données du navigateur peut supprimer le classement. Renommer ou déplacer un fichier peut nécessiter de le reclasser.

## 🆕 Version 1.2

- Panneau des catégories élargi à 440 px par défaut.
- Réglage de 300 à 750 px, limité selon la largeur de l'écran.
- Noms sur une seule ligne, avec points de suspension et infobulle si nécessaire.
- Boutons de gestion compacts et retrait réduit des sous-catégories.
- Conservation du stockage de classement des versions précédentes sur la même adresse web.

## ⚙️ Technologies et compatibilité

HTML5, CSS3 et JavaScript natif, File System Access API, IndexedDB et localStorage. Chrome ou Edge sont recommandés. Une sélection de dossier alternative existe pour les navigateurs sans API compatible ; elle doit être répétée pour actualiser les fichiers. Le lecteur dépend du support PDF du navigateur.

Les aperçus utilisent des icônes PDF génériques. La recherche ne couvre pas le texte interne des PDF.

---

**MOHAMED PDF VAULT** — Bibliothèque personnelle · Version 1.2
