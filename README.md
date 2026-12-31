# Supermarché La Villageoise

Site vitrine et catalogue statique, sans dépendance ni étape de compilation.

## Lancer en local

Ouvrir `index.html` dans un navigateur. Pour un test plus proche d'un hébergement web, lancer un serveur statique depuis ce dossier, par exemple `python3 -m http.server 8000`, puis visiter `http://localhost:8000`.

## Publier

Publier le contenu de ce dossier sur un hébergement de fichiers statiques, par exemple GitHub Pages, Netlify ou Cloudflare Pages. Aucun secret ni serveur n'est requis pour afficher le catalogue.

## Limites à connaître avant une utilisation commerciale

- Le catalogue et le numéro de paiement sont conservés dans le `localStorage` du navigateur : les changements admin ne sont visibles que sur l'appareil qui les a effectués.
- Le code admin `2010` est dans le JavaScript public. Il ne protège pas réellement l'administration et doit être remplacé par une authentification serveur avant de gérer des données sensibles.
- Le site ne traite ni ne vérifie les paiements. Le bouton WhatsApp ouvre un message préparé que le client doit envoyer.
- Les photos distantes nécessitent une connexion Internet. Les photos importées depuis l'appareil sont stockées dans le navigateur et peuvent dépasser son quota.
