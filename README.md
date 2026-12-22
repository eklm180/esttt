# Site Vibe Studio

Site statique : aucun programme à installer, rien à compiler. Il suffit de déposer ces fichiers.

## Mettre les fichiers sur GitHub

1. Sur github.com, crée un nouveau dépôt, par exemple `vibe-studio-site`.
2. Clique sur « uploading an existing file ».
3. Glisse tout le **contenu** de ce dossier (pas le dossier lui-même). `index.html` doit se trouver à la racine du dépôt.
4. Clique sur « Commit changes ».

## Mettre le site en ligne avec Cloudflare Pages

1. Crée un compte sur Cloudflare, puis va dans « Workers & Pages » et crée un projet Pages.
2. Connecte ton compte GitHub et choisis le dépôt.
3. Laisse la commande de build vide et mets `/` comme dossier de sortie.
4. Déploie. Le site se met ensuite à jour à chaque modification sur GitHub.

## Où modifier quoi

Tout est dans `index.html` :

- **Prix et noms des offres** : cherche `const F=`
- **Contenu de chaque offre** : cherche `const IN=`
- **Phrase sous le prix** : cherche `WY=` (les économies y sont écrites à la main)
- **Tableau comparatif** : cherche `const TT=`
- **Lien Discord** : cherche `discord.gg/m73Wggr4dt` et remplace-le partout
- **Panel** : cherche `const PANEL_URL=` et mets l'adresse entre les apostrophes. Le bouton « Se connecter au panel » apparaît dans l'espace client.
- **Gratuit et Docs** : cherche `v-gratuit` et `v-docs` pour remplir ces deux pages
- **Images de la base** : remplace les fichiers `images/base-….webp`
- **Vidéo** : remplace `video/panel.mp4`, en gardant le même nom

## À faire avant l'ouverture

- Ajouter les mentions légales, les CGV et la politique de confidentialité.
- Pour l'aperçu du lien sur Discord : dans `index.html`, remplace `images/partage.jpg` par l'adresse complète, par exemple `https://ton-site.fr/images/partage.jpg`.

## Recevoir les tickets dans Discord

Le formulaire de la page Support envoie les tickets au fichier `functions/api/ticket.js`. Il fonctionne sur Cloudflare Pages, pas sur GitHub Pages.

1. Sur Discord, crée un salon privé réservé à l'équipe, par exemple « tickets-site ».
2. Dans les paramètres du salon : Intégrations, Webhooks, Nouveau webhook, puis « Copier l'URL ».
3. Sur Cloudflare, ouvre ton projet Pages, puis Settings, Variables and Secrets. Ajoute un secret nommé `DISCORD_WEBHOOK` et colle l'URL.
4. Relance un déploiement, puis envoie un ticket d'essai depuis le site.

Ne mets jamais l'URL du webhook dans GitHub : toute personne qui la possède peut écrire dans ton salon. Tant que ce réglage n'est pas fait, le site propose au client de copier son ticket et de le coller sur Discord.

## Activer la connexion à l'espace client

Tant que ces réglages manquent, la page dit au client que la connexion n'est pas encore ouverte.

1. **Secret de session** : dans Cloudflare (Settings, Variables and Secrets), ajoute un secret `SESSION_SECRET` avec au moins 32 caractères au hasard. Un générateur de mots de passe suffit. Si tu le changes, tout le monde est déconnecté.
2. **Discord** : sur discord.com/developers, crée une application. Dans OAuth2, ajoute l'adresse de retour `https://ton-site.fr/api/connexion/retour` avec ton vrai domaine. Puis ajoute dans Cloudflare `DISCORD_CLIENT_ID` et le secret `DISCORD_CLIENT_SECRET`.
3. **E-mail** (facultatif) : crée un compte sur resend.com, vérifie ton domaine, puis ajoute le secret `RESEND_API_KEY` et la variable `EMAIL_FROM`, par exemple `Vibe Studio <connexion@ton-site.fr>`.
4. Dans Cloudflare, limite le nombre de demandes sur `/api/connexion/email` et `/api/ticket` (règle de « rate limiting »), pour éviter les abus.
5. Relance un déploiement et teste.

La connexion dit qui est la personne, pas si elle est cliente : n'affiche rien de privé dans l'espace client sans vérifier la commande côté serveur. Ton panel doit garder sa propre protection. Ne mets aucun de ces secrets dans GitHub.
