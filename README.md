# L’atelier secret — Magie de Noël

Site statique du cadeau « Magie de Noël de la part de ton secret Santa ». Il présente dix tutoriels en français, dans l’ordre choisi pour le cadeau. Aucun compte, build ou service applicatif n’est nécessaire.

## Voir le site en local

Ouvrir `index.html` dans un navigateur. Les liens YouTube demandent une connexion Internet.

## Publier sur GitHub Pages

Le dépôt distant est `Jerom138/magie`. Le site utilise des chemins relatifs et son fichier `index.html` est à la racine : il fonctionne donc sous l’adresse de projet `https://jerom138.github.io/magie/` une fois Pages activé.

1. Envoyer les fichiers sur la branche `main` du dépôt distant.
2. Sur GitHub, ouvrir **Settings → Pages**.
3. Sous **Build and deployment**, choisir **Deploy from a branch**, puis `main` et `/ (root)`, et enregistrer.
4. Attendre la publication, puis vérifier l’adresse affichée par **Visit site**, les dix liens et le rendu sur tablette.

Le fichier `.nojekyll` évite un traitement Jekyll inutile. La procédure suit la [documentation GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

## Carte cadeau et QR code

L’URL publique `https://jerom138.github.io/magie/` a été vérifiée avant la génération du QR code. La [carte A6](cadeau/carte.html) s’ouvre dans le navigateur et s’imprime à 100 %, sans en-tête ni pied de page. Le QR code est aussi disponible seul en [SVG](cadeau/qr-magie.svg) et en [PNG](cadeau/qr-magie.png). Tester le scan réel sur un téléphone avant d’offrir la carte.

## Préparer le cadeau

Voir [la fiche parent](docs/preparation-cadeau.md) pour le matériel à rassembler, les pochettes numérotées et les points à vérifier avant de les fermer.
