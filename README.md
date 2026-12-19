# Portfolio de Thomas

Site vitrine responsive réalisé pour le challenge du Workshop 3. Le projet utilise HTML5, CSS3 et JavaScript sans framework.

## Structure du projet

```text
portfolio-thomas/
├── index.html
├── styles.css
├── script.js
├── favicon.svg
├── README.md
└── assets/
    ├── portrait-thomas.png
    ├── dashboard.png
    ├── portraits.png
    ├── typographie.png
    └── cv-thomas.pdf
```

Les chemins dans `index.html` supposent que les fichiers du site sont à la racine du projet et que les images et le CV sont dans `assets/`.

## Lancer le site en local

### Option 1 — navigateur

Ouvrir `index.html` dans un navigateur. Pour actualiser facilement le rendu après chaque modification, utiliser de préférence Live Server dans Visual Studio Code.

### Option 2 — Visual Studio Code et Live Server

1. Ouvrir le dossier `portfolio-thomas` dans VS Code (**Fichier → Ouvrir un dossier…**).
2. Installer l’extension **Live Server** si nécessaire.
3. Faire un clic droit sur `index.html`, puis choisir **Open with Live Server**.
4. Après une modification, enregistrer avec `Ctrl + S` et actualiser la page.

## Technologies et ressources

- **HTML5** : structure sémantique, sections de page, navigation et formulaire.
- **CSS3** : styles, Flexbox, Grid et adaptation responsive pour ordinateur et mobile.
- **JavaScript** : ouverture et fermeture du menu sur petit écran.
- **Police** : Heebo, chargée depuis Google Fonts.
- **Icônes de réseaux sociaux** : Font Awesome 6.5.2, chargé depuis cdnjs.

La police et les icônes sont des ressources externes : une connexion Internet est nécessaire pour les charger. Les images du portfolio et le CV, eux, sont stockés localement dans `assets/`.

## Accessibilité et contrôle qualité

- Les images de contenu ont des attributs `alt` descriptifs.
- Les champs du formulaire sont associés à des étiquettes `label`.
- La page déclare le français avec `lang="fr"` et suit une hiérarchie de titres.
- Tester le rendu à différentes largeurs (mobile, tablette et ordinateur).
- Valider le HTML avec le [validateur W3C HTML](https://validator.w3.org/) et le CSS avec le [validateur W3C CSS](https://jigsaw.w3.org/css-validator/).
- Pour de meilleures performances, utiliser des images compressées et adaptées à leur taille d’affichage.

## Publication avec GitHub Pages

1. Déposer `index.html`, `styles.css`, `script.js`, `favicon.svg` et `assets/` à la racine du dépôt GitHub.
2. Dans **Settings → Pages**, choisir la branche `main` et le dossier `/(root)`.
3. Après le déploiement, ouvrir l’URL GitHub Pages du dépôt et tester les liens, le téléchargement du CV et l’affichage mobile.

## Personnalisation avant livraison

- Vérifier que les images dans `assets/` portent exactement les noms référencés dans `index.html`.
- Vérifier les coordonnées, les liens de réseaux sociaux et le PDF du CV avant toute publication publique.
- Les liens sociaux sont actuellement des liens vers les pages générales d’Instagram, X/Twitter et Facebook : les remplacer par les URL des profils de Thomas si elles sont disponibles.
- Le formulaire utilise `mailto:` ; son fonctionnement dépend du logiciel de messagerie configuré sur l’appareil. Il ne s’agit pas d’un formulaire connecté à un service d’envoi côté serveur.
