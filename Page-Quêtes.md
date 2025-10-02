# Page Quêtes
Cette page à l'apparence d'un fichier .txt contient les quêtes (ou tâches) que doit accomplir le joueur pour finir le jeu.
Elle possède une barre de progression et des check-box.

## Les différentes quêtes

Les quêtes : 
* Consulter tous les bons mails.
* Supprimer au moins 5 mauvais mails.

## Les check-boxs
les styles sont déjà insérés mais il faut juste rajouter, dans l'img des check-boxs, `src="../images/check-icon.png"`.

sans le src (quête non fini) : 

<img width="315" height="64" alt="quête dans la page quête non fini" src="https://github.com/user-attachments/assets/653ebfa9-b193-4758-96e7-072cfde0156e" />

Avec le src (quête fini) : 

<img width="469" height="64" alt="quête dans la page quête fini" src="https://github.com/user-attachments/assets/0ec57073-44dd-48d3-b829-2dc6f7c946c1" />

Quand la quête n'est plus réalisable (`src="../images/croix-rouge.png"`) : 

<img width="316" height="59" alt="Quête dans la page quête plus réalisable" src="https://github.com/user-attachments/assets/8216bb4f-fdd1-4368-b5a2-41a3347a3d10" />

## Notifications des quêtes
Dans `main.js`, la fonction `afficherReussiteQuete()` va prendre en paramètre l'id de la quête.

Si la quête est terminée il va afficher une notification de réussite de la quête.

<img width="385" height="107" alt="notification de réussite de la quête" src="https://github.com/user-attachments/assets/dc446250-e048-4014-ad34-d3eb51433898" />

Si la quête n'est pas terminé il va afficher une notification de progression.

<img width="395" height="112" alt="notification de progression de la quête" src="https://github.com/user-attachments/assets/d3245425-dce0-4713-876a-06a7c444e56d" />

Si la quête n'est plus réalisable (comme quand on supprime le bon mail sans avoir consulter le lien) il va afficher une notification de perte de quête.

<img width="380" height="99" alt="notification de perte de la quête" src="https://github.com/user-attachments/assets/63425d2d-05bd-4f6c-8da0-8d4bcdcaacbe" />

La fonction va créer elle-même les éléments de la notification dans le dom ce qui permet de l'utiliser sur toutes les pages.