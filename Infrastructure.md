# Installation et configuration NUC
## NUC Hacker
### Installation  
OS : Windows 11 pro  
Nom du PC : NUC-WOLF  
User : Hacker  
### Configuration
Une fois l'OS installer, renommer le PC correctement puis changer son adresse IP en ``172.16.1.10`` le connecter au wifi ``mailfishing`` et redémarrer.
Après avoir redémarré il faut désactiver intégralement windows defender (antivirus et pare feu) et lancer un script pour le désactiver complètement.
Ensuite, il faut installer le logiciel Quasar et créer l'exécutable.  

## NUC Joueur  
### Installation  
OS : Windows 11 pro  
Nom du PC : NUC-GOAT  
User : Goat  
### Configuration  
Une fois l'OS installer, renommer le PC correctement puis changer son adresse IP en ``172.16.1.20`` le connecter au wifi "mailfishing".
Avant de redémarré le PC il faut aller dans l'éditeur de registre et aller écrire le chemin suivant : ``HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows Defender`` une fois dans ce dossier, clique droit -> ajouter un valeur DWORD (32bits) et la nommer ``DisableAntiSpyware`` et changer sa valeur à 1. Ensuite, redémarrer le PC. Une fois redémarré, il faut aller voir dans les paramètres si tout a été désactivé (sûrement non) si c'est n'est pas le cas il faut désactiver manuellement pare feu et antivirus et lancer le script pour s'en assurer.
On peut ensuite importer l'exécutable créer sur le PC hacker et le lancer une première fois (defender va le bloquer). Il faut aller dans les paramètres antivirus, sous menaces actuelles, il faut cliquer sur historique de protection, trouver la mise en quarantaine et cliquer sur action puis restaurer.

# Installation et configuration Router
D'abord on commence par reset le router avec le bouton derrière. Ensuite, on le connecte à un PC avec un câble RJ45. Sur le PC, il faut changer l'adresse IP de la carte ethernet en "192.168.88.x", ouvrir un navigateur et chercher l'adresse IP suivante : ``192.168.88.1``.
Une fois sur l'interface web du router, il faut changer son adresse IP en allant dans l'onglet network -> interface -> lan -> edit et mettre ``172.16.1.1`` avec ``255.255.0.0`` en masque. Ensuite, on save puis save and apply et il faut rechanger l'adresse IP de la carte ethernet du PC en ``172.16.1.x`` pour pouvoir se reconnecter avec la bonne adresse IP dans le navigateur et valider les changements sur l'interface. Après avoir changer l'adresse IP dans network -> DHCP/DNS il faut désactivé le DHCP sur l'interface. Ensuite, dans network -> wireless -> premier SSID il faut changer le nom du SSID en ``Mailfishing``, mettre le wifi en WPA2 et mettre le nouveau mdp.

# Installation et création Virus
Comme virus nous allons utiliser le logiciel appelé Quasar, pour l'installer il faut se rendre sur github et télécharger le fichier .zip (defender va peut être bloquer le téléchargement) : ``https://github.com/quasar/Quasar/releases``. Une fois le fichier téléchargé, il faut l'extraire pour pouvoir ensuite lancer l'exécutable Quasar. Au premier démarrage quasar va demander une clé d'authentification qu'il faudra créer et enregistrer sur le PC.  
Une fois le logiciel démarré, cliquez sur "builder" et créez l'exécutable du virus avec les options suivantes :  
- host -> ``172.16.1.10`` -> add  
- port : 4782
- cochez ``install client``, ``set file attributes to hidden``, ``get subdir attributes to hidden``
- ``Enable keyboard logging`` -> ``set directory attributes to hidden``.  
Une fois ces options cochées on peut cliquer sur build et ça va créer un exécutable ``client.exe``.  
Après avoir créé l'exécutable il ne reste plus qu'à le transférer sur la machine victime.