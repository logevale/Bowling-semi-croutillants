# Semi-Croustillant Bowling - Prototype V1

Maquette HTML interactive du projet Android Semi-Croustillant Bowling.

## Utilisation avec GitHub Desktop

1. Extraire cette archive.
2. Dans GitHub Desktop, ouvrir le dépôt local `bowling-semi-croutillants` (File > Add local repository, ou Clone repository).
3. Copier le fichier `index.html` de cette archive à la racine du dépôt, en remplaçant l'ancien.
4. Dans GitHub Desktop, saisir un résumé de modification, puis **Commit to main** et **Push origin**.
5. Ouvrir le site GitHub Pages pour vérifier le déploiement.

## Contenu

- `index.html` : prototype interactif autonome, sans dépendances externes.

## Limites connues

- Il s'agit d'une maquette HTML, pas encore d'un APK Android.
- La synchronisation Google Drive n'est pas implémentée.
- La sauvegarde automatique tente IndexedDB puis localStorage ; si ces API sont bloquées, utiliser Exporter/Importer une sauvegarde JSON.
- Les données sont locales au navigateur et au domaine du site ; elles ne sont pas partagées entre téléphones.
