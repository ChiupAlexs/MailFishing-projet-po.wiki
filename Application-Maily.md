# Application Maily
Cette page permet la gestion des mails.
Le but sera de supprimer les mauvais mails et garder les bons mails.
Si un bon mail est supprimé le joueur perdra du temps et des points.

Voici les différentes fonctionnalités de l'application : 
## Chargement des mails
Les mails sont stockés dans le dossier `json` dans deux fichiers json.

`mail.json` contient les mauvais mails et `vraimail.json` contient les bons mails.

La fonction `loadMails()` est lancé lors du chargement de la page et récupère les mails de ses deux fichiers et les mets dans 2 listes js séparées pour que l'on puisse ensuite choisir combien de bons mails et de mauvais mails on veut.

Puis, la fonction va modifier dynamiquement la page html pour ajouter les mails

## Affichage des mails aléatoires
Cette fonctionnalité va permettre d'afficher certains mails du fichier json (9 faux et 1 vrai) et que ce ne soit pas les mêmes à chaque fois.
Pour cela nous avons implémenté dans la fonction `loadMails()` une boucle while qui va parcourir 9 fois la liste des faux mails en prenant un index aléatoire grâce à `Math.random()`. C'est le même procédé pour le vrai mail la boucle va juste parcourir 1 seule fois.

## Choix de date aléatoire pour les mails
Lorsqu'on charge les mails (dans `loadMails()`) une date aléatoire entre le 1er septembre et aujourd'hui va être généré et définis dans chaque mail.

Cette fonctionnalité est utile pour avoir une expérience encore plus unique sur l'application.

## La persistance des données
Dans une application, une chose importante serait de pouvoir garder les mails déjà supprimés et les mails gardés entre les différentes pages sans devoir recommencer le trie des mails à chaque fois qu'on entre dans la page maily.

Pour cela `sessionStorage` a été utilisé.

Cette classe est similaire à la classe localStorage mais sessionStorage garde en mémoire que jusqu'à la fermeture de l'onglet ou, dans notre cas, jusqu'à la fermeture de l'application.

### Fonctionnement

Dans la fonction `loadMails()`, il vérifie s'il y a une entrée dans le sessionStorage 'mails' et s'il y en a une il la prend et sinon il charge les mails normalement pour qu'ensuite il puisse les sauvegarder dans le sessionStorage. 

Alors lorsqu'il lance la première fois l'application mail, il va prendre des nouvelles données.
