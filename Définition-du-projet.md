
## Aspect Technique
Pour se projet nous avons opté pour utiliser un framework d'application qui s'appelle electron. Avec ceci nous l'accompagnons du langage HTML/CSS puis Javascript.

## Electron 
C'est un framework permettant de construire des applications de bureau en utilisant JavaScript, HTML et CSS. En intégrant Chromium et Node.js dans son exécutable, Electron vous permet de maintenir une seule base de code JavaScript et de créer des applications multiplateformes qui fonctionnent sur Windows, macOS et Linux — aucune expérience de développement d'applications natives n'étant requise.

## Côté infrastructure
Nous Avons 2 NUC qui seront liés entre eux via un wifi pour gérer la distribution des virus et voir ce qui se passe sur les différents postes quand le joueur se fera hacker. Pour ce qui est des écrans, nous aurons un écran de bureau pour le joueur, et pour le hacker, nous aurons un écran de bureau et une télé qui seront dupliqués pour pouvoir faciliter la gestion de la personne derrière le poste hacker et pouvoir montrer l'interface et ce que l'on fait aux visiteurs.

## Virus
Pour les virus il y aura un logiciel "Quasar" qui permet de créer un exécutable avec les options que l'on veut pour aller le déposer dans le PC victime et ainsi faire la liaison. Une fois le virus activé et la connexion avec Quasar sur le PC attaquant, le logiciel aura un accès complet à distance du PC. Il a un keylogger intégrer, on peut prendre le contrôle à distance graphiquement ou en lignes de commandes, envoyer des fenêtres pop up avec un message de notre choix, éteindre, redémarrer, etc. On pourra ainsi faire plusieurs démonstrations différentes avec les différents joueurs et pas avoir un seul scénario de virus qui fait toujours la même chose. Par contre il faudra que quelqu'un soit derrière le poste hacker pour envoyer gérer cette application.

# Les différentes étapes (Joueur)

## Introduction
* Le jeu se lance dans le menu de démarrage :
  * Bouton Jouer / Options
    * Clic sur le bouton Jouer → lance le jeu
    * Clic sur le bouton Options → renvoie à la page des options
  * Musique de fond
  * Image animée et nom du jeu

* Affichage du bureau
  * Dès que le bureau s'affiche, un narrateur apparaît et explique au joueur par où commencer et le met dans le contexte (avec le dossier des quêtes)
  * Une fois les explications terminées, le narrateur propose de cliquer sur un lien qui ramène au premier "piège" pour prévenir le joueur de faire attention
  * Bouton qui apparaît pour lancer le timer après la prévention
  * Le timer démarre

## Déroulement des quêtes
* Les différentes quêtes que la liste comprendra : 
  * Répondre au message du Boss
    * Ouvrir "Messages" -> aller dans la conversation du boss -> lui répondre par un message prédéfini
  * Consulter et faire du tri
    * Ouvrir la boîte mail -> supprimer les faux mails et garder les bons

Il y aura un timer et une barre de progression pour montrer l’avancée au joueur. Cependant, si celui-ci supprime un bon mail, sa progression reculera.

* Malus : Le joueur perd des secondes dès qu'il fait une erreur et cela comprend les éléments suivants : 
  * Suppression d'un bon mail
  * Cliquer sur un mauvais lien
  * Répondre aux personnes dans les messages alors qu'il doit travailler
* Obstacles : Ils sont là pour déstabiliser le joueur durant le jeu, comme : 
  * Des pop-up si le joueur a cliqué sur un mauvais lien
  * Des messages des collègues dans un groupe qui se raconte leur weekend
  * Des pubs qui s'affiche en fenêtré
  * Sur le bon mail, le lien se déplacera

(Dès qu'il s'est fait hacker, on pourra voir sur un écran ce qui se passe en parallèle du jeu)
(Dès qu'il s'est fait hacker, une fenêtre de pause s'affiche en indiquant le temps qu'il a perdu, en attendant qu’on lui montre, si intéressé)

### Les différentes animations qu'il y aura une fois hacké
* La fausse poste qui envoie des mails sur les colis
* Des faux liens
* Des mauvaises pièces jointes à télécharger
* QR-Code
* Pop-up de fenêtre
* Glitch


## Fin du jeu
Une fois que le lien du bon mail a été cliqué et que les quêtes sont finies : 
* si les autres quêtes ne sont pas terminées, il ne pourra pas cliquer sur le lien du bon mail
* une fois cliqué, un écran de victoire s'affiche et le jeu est finit

# Les différentes étapes (Hackeur)
Le NUC du hacker aura le logiciel Quasar ouvert et il faudra juste cliquer sur le bouton "start listening" et attendre que le joueur clique sur un lien qui lance l'exécutable sur le PC victime pour pouvoir commencer la démonstration. Il devra donc effectuer ces actions manuellement.

## Type de Virus
* KeyLoger : permet d'enregistrer les touches du clavier de la cible.
* Cheval de troie : permet de prendre le contrôle de l'ordinateur de la cible par ligne de commande ou interface graphique.

** Affichage du processus
Si le joueur active un virus dissimulé dans les mails, La tv reliée à l'ordinateur du hackeur s'allumera pour afficher ce qu'il se passe.
Dans le jeu une fois le virus activé il y aura un écran de pause comme quoi l'ordinateur est attaqué par un virus. Le joueur perd du temps sur son chrono et peut relancer la partie à tout moment. (une fois les explications terminées).


