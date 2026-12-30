SIMULATEUR IMMOBILIER - INSTALLATION GITHUB PAGES

1. Créer un dépôt public GitHub : simulateur-immobilier.
2. Envoyer TOUS les fichiers de ce ZIP à la RACINE du dépôt (pas le ZIP lui-même).
3. GitHub > dépôt > Settings > Pages > Deploy from a branch > main > /(root) > Save.
4. Ouvrir https://nicodvpt.github.io/simulateur-immobilier/ après publication.
5. Sur iPhone : ouvrir dans Safari > Partager > Sur l’écran d’accueil > Ajouter.

Le stockage des paramètres utilise localStorage : il reste propre à chaque navigateur et site.
La première ouverture nécessite Internet ; ensuite le service worker permet un usage hors connexion après mise en cache.
Pour mettre à jour l’application, remplacer les fichiers du dépôt et changer CACHE dans sw.js (v1 en v2).
