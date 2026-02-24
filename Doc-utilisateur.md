# Inventaire
Le projet MailFishing est composé de 2 postes séparer d’un mur
- Le poste de l’employé
- Le poste de l’Hacker
<img width="681" height="603" alt="image" src="https://github.com/user-attachments/assets/1cc00542-4983-4cc8-9122-548954e97c33" />  

Le joueur sera l’employé et la personne qui joue l’hacker sera une personne responsable du stand donc un apprenti.  

**Le poste de l’employé se compose de**  
- un NUC
- un écran
- clavier/ souris
- feuille de données
- post-it divers dont un avec le mot de passe
- 2 haut-parleurs  
**Le poste de l’hacker se compose de :**
- un Laptop
- Un Access point  

# Installation  
Tout d’abord, allumer le NUC *(mdp : Pèléasyxerrt)* et ensuite, il devrait y avoir un raccourci pour le jeu mailfishing. 
Si il y a le « Activer Windows » en bas à droite de l’écran : Ouvrez un invite de commande en administrateur et entrez la commande ``slmgr /rearm`` puis redémarrez le PC.
**Le PC doit être connecter au réseau wifi de MailFishing**
Après suivez ce chemin pour trouver le .exe du jeu :
**dist/MailFishing-win32-x64/MailFishing.exe**
L’application ressemble au logo d’électron (mdp du jeu : ``Le1r0T``):  
<img width="110" height="110" alt="image" src="https://github.com/user-attachments/assets/ca4f500a-b25f-4196-867d-f9e80ae14646" />  
 
Ensuite allumer le PC de l’hacker *(mdp : Admlocal2)*, **connectez-le également au réseau wifi de MailFishing** si ce n’est pas encore fait puis lancez l’application qui se nomme **Quasar**.  

**Attention : Le firewall est déjà désactivé sur ce poste et c’est normal car s’il est activé les échanges entre les 2 postes ne fonctionneront pas !!!**  

Après avoir lancé Quasar, testez si quand on appuie sur un des mauvais liens dans le jeu que le PC se connecte à Quasar pour pouvoir envoyer des commandes et autre virus. Si tout fonctionne le stand est opérationnel et prêt à être utilisé.  

# Fonctionnement de Quasar  
Quand vous lancez Quasar vous avez une interface qui contient plusieurs fonctionnalités et une vue sur les PC qui sont connectés avec adresse IP et nom etc. 
Vous pouvez : Faire afficher des fenêtres sur l’autre PC en personnalisant le message d’erreur ou alerte, prendre contrôle de la souris, afficher son écran sur votre écran etc. Le but est de lui montrer qu’est ce qui peut se passer s’il appuie sur un mauvais lien, mais il ne faut pas exagérer et fermer le jeu en faisant un Shutdown par exemple.  
<img width="883" height="399" alt="image" src="https://github.com/user-attachments/assets/0f174a55-9d9e-4101-8d7a-354e0aea96c2" />  

Si vous ne voyez pas de PC connecter au début en lançant Quasar c’est totalement normal car le PC du joueur se connectera uniquement s’il appuie sur un mauvais lien ce qui déclenche les virus. Pour que Quasar écoute les connexions sur le port défini et puisse se connecter à la victime, il faut cliquer sur Settings et en haut à droite de la petite fenêtre qui se sera ouverte cliquer sur « start listening » et « Save » en bas de la fenêtre.  

Pour les liens qui ouvriront un formulaire et lancent le virus également, il y aura la fonctionnalité de keylogger qui pourra être sympa à leur montrer une fois qu’ils ont fini de remplir ce formulaire.  

**Exemples d’utilisation de Quasar :**  
Prendre le contrôle de la souris via le remote desktop sous User support.  
Envoyer un pop-up à l’écran avec Show Messagebox sous User support.  
Exemple :  
WARNING -> Vous vous êtes fait hacker -> OK -> Error  
Envoyer des commandes en remote Shell sous Administration.  
Exemples :  
- start C:\Users\Goat\Desktop\Virus.txt
- start /B "" "C:\Users\Goat\Destktop\FBIOpenUp.wav"  
*Les commandes sont stockées dans le fichier commandes.txt sur le laptop hacker prêtes copier-coller pour gagner du temps.*  


