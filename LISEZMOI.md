# Darts Autoscore – mise en ligne et installation

Mise en ligne gratuite avec GitHub Pages :
1. Créez un compte sur github.com, puis un dépôt public nommé `darts-autoscore`.
2. Dans le dépôt, « Add file » → « Upload files » : déposez tous les fichiers de ce dossier (index.html, manifest.webmanifest, sw.js, les deux icônes), puis « Commit changes ».
3. Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)` → Save.
4. Après une ou deux minutes, l’app est en ligne sur `https://VOTRE-NOM.github.io/darts-autoscore/`.

Installation sur le téléphone :
- Android (Chrome) : ouvrez l’adresse, menu ⋮ → « Installer l’application ».
- iPhone (Safari) : ouvrez l’adresse, Partager → « Sur l’écran d’accueil ».

L’app fonctionne ensuite hors connexion. Après une mise à jour des fichiers, changez `volee-v1` en `volee-v2` dans sw.js pour que les téléphones récupèrent la nouvelle version.
Les images collectées pour l’IA restent sur le téléphone : exportez-les régulièrement.
