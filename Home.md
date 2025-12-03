Bienvenue au projet MailFishing-projet-po.

Pour installer le jeu : 
- Installer l'infrastructure à partir de la page [Infrastructure](https://github.com/ChiupAlexs/MailFishing-projet-po/wiki/Infrastructure).
- Il faut cloner le projet Github dans un pc à part en utilisant L'IDE de JetBrains Webstorm.
- Il faut installer npm si il n'a pas été déjà installé sur le pc.
- Dans la racine du projet, faire la commande ```npm install```
- Puis la commande ```npm run dev``` pour tester si tous les packages ont bien été installés
- Pour lancer le projet en local sans faire de dist, faites la commande ``npm run start``.
- Puis la commande ```npx electron-packager . MailFishing --platform=win32 --arch=x64 --out=dist --overwrite```
- Puis il faut mettre le dossier ```dist``` sur le nuc avec un support de stockage externe.
- Lancer le fichier .exe.
- Le jeu est censé se lancer.
 
Les objectifs se trouvent dans la page [Objectifs](https://github.com/ChiupAlexs/MailFishing-projet-po/wiki/Objectifs-pour-les-groupes-de-reprise-du-projet).