# Corpus des comptes publics français au Maroc

Ce dépôt accueille une application Web autonome, utilisable hors ligne, pour consulter et maintenir le corpus des comptes publics français au Maroc.

Après fusion de la pull request, ouvrir `index.html` dans un navigateur récent. Aucun serveur, aucune installation et aucune connexion Internet ne sont nécessaires.

## Saisie administrateur et tendances

L’interface intègre un tableau de saisie des statistiques administrateur, une ligne par compte et par mois. Les changements valides sont enregistrés dans le `localStorage` du navigateur. Les interactions, taux d’engagement, moyennes et tendances sont calculés à partir des valeurs saisies, sans reconstituer les valeurs absentes.

Les comptes et les relevés administrateur sont inclus dans les copies HTML à jour et les sauvegardes JSON. Des exports CSV distincts sont également disponibles pour les comptes et pour les relevés.

## Exports Excel et PowerPoint

Le bouton « Exporter le classeur Excel consolidé (.xlsx) » produit un classeur avec trois feuilles : synthèse de l’audience, données consolidées et comptes. La synthèse présente la première et la dernière audience disponible, l’augmentation absolue et le pourcentage lorsque l’historique le permet.

Le bouton « Exporter la slide PowerPoint du compte analysé » produit une slide `.pptx` avec les courbes de taux d’engagement et d’audience administrateur, la progression calculée et un rappel méthodologique. Ces fichiers Office sont générés localement, sans bibliothèque distante ni service en ligne.
