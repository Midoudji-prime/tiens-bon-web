# Tiens Bon – version web (iPhone)

Version installable de l'appli Tiens Bon, pour les iPhone (et tout navigateur).

## Installer sur iPhone

1. Ouvre le lien de l'appli dans **Safari**.
2. Touche **Partager** (le carré avec une flèche), puis **« Sur l'écran d'accueil »**, puis **Ajouter**.
3. Ouvre toujours l'appli depuis la nouvelle icône : c'est là que tes données sont gardées.

## Fonctionnement

- `index.html` est la même page que dans l'appli Android (`tiens-bon/app/src/main/assets/index.html`). Elle détecte si elle tourne dans l'appli Android ou dans un navigateur.
- Hors ligne grâce à `sw.js`. Le groupe et la discussion passent par Firebase Realtime Database.
- Données personnelles (série, raisons, historique) gardées dans le téléphone (localStorage).

## Limites par rapport à Android

Pas de notifications appli fermée, pas de rappel du soir, pas de widget, fonds d'écran à enregistrer puis appliquer à la main.
