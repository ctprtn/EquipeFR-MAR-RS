# Corpus des comptes publics français au Maroc

![Aperçu de l’interface autonome](docs/apercu-interface.png)

Ce dépôt accueille une application Web autonome, utilisable hors ligne, pour consulter et maintenir le corpus des comptes publics français au Maroc.

Après fusion de la pull request, ouvrir `index.html` dans un navigateur récent. Aucun serveur, aucune installation et aucune connexion Internet ne sont nécessaires.

## Premier transfert aux équipes

Le fichier à diffuser est `index.html`. Il peut être copié sur un poste de travail puis ouvert par double-clic, sans installation ni serveur. Chaque équipe peut saisir ses relevés administrateur dans l’interface, puis partager son travail avec une copie HTML à jour ou une sauvegarde JSON. Les exports `.xlsx` et `.pptx` sont prévus pour les restitutions et présentations.

## Saisie administrateur et tendances

L’interface intègre un tableau de saisie des statistiques administrateur, une ligne par compte et par mois. Les changements valides sont enregistrés dans le `localStorage` du navigateur. Les interactions, taux d’engagement, moyennes et tendances sont calculés à partir des valeurs saisies, sans reconstituer les valeurs absentes.

Les comptes et les relevés administrateur sont inclus dans les copies HTML à jour et les sauvegardes JSON. Des exports CSV distincts sont également disponibles pour les comptes et pour les relevés.

## Réseau des interactions entre comptes

Le module « Réseau des interactions entre comptes du corpus » permet de saisir des relations orientées entre deux comptes : source, cible, plateforme, type, mois, volume et URL de preuve facultative. Le nuage SVG affiche les comptes sous forme de nœuds et les relations sous forme de flèches, avec une épaisseur proportionnelle au volume. Des filtres et une liste modifiable complètent le graphe.

Les interactions initiales sont vides : aucune relation n’est déduite ou inventée. Elles sont conservées dans le `localStorage`, les copies HTML, les sauvegardes JSON, un export CSV dédié et la feuille « Interactions » du classeur Excel consolidé.

## Exports Excel et PowerPoint

Le bouton « Exporter le classeur Excel consolidé (.xlsx) » produit un classeur avec trois feuilles : synthèse de l’audience, données consolidées et comptes. La synthèse présente la première et la dernière audience disponible, l’augmentation absolue et le pourcentage lorsque l’historique le permet.

Le bouton « Exporter la slide PowerPoint du compte analysé » produit une slide `.pptx` avec les courbes de taux d’engagement et d’audience administrateur, la progression calculée et un rappel méthodologique. Ces fichiers Office sont générés localement, sans bibliothèque distante ni service en ligne.
