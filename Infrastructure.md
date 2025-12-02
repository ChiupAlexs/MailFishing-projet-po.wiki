# Installation et configuration NUC
## Laptop Hacker
### Installation  
OS : Windows 11 pro  
Nom du PC : AIF-OP-ATELUTI  
User : Utilisateur Atelier  
### Configuration
Une fois l'OS installé, changez son adresse IP en ``172.16.1.10`` le connecter au wifi ``mailfishing`` et redémarrez.
Après avoir redémarré il faut désactiver intégralement windows defender [(Désactivation Defender)](https://github.com/ChiupAlexs/MailFishing-projet-po/wiki/Infrastructure#d%C3%A9sactivation-defender).
Ensuite, il faut installer le logiciel Quasar et créer l'exécutable [(Installation Quasar et Création .exe)](https://github.com/ChiupAlexs/MailFishing-projet-po/wiki/Infrastructure#installation-et-cr%C3%A9ation-virus).  

## NUC Joueur  
### Installation  
OS : Windows 11 pro  
Nom du PC : NUC-GOAT  
User : Goat  
### Configuration  
Une fois l'OS installé, renommez le PC correctement puis changez son adresse IP en ``172.16.1.20`` le connecter au wifi "mailfishing".
Avant de redémarrer le PC il faut d'abord désactiver windows defender [(Désactivation Defender)](https://github.com/ChiupAlexs/MailFishing-projet-po/wiki/Infrastructure#d%C3%A9sactivation-defender).
On peut ensuite importer l'exécutable du virus créé sur le PC hacker et le lancer pour tester son fonctionnement. Pour pouvoir lancer le jeu, il faut prendre la ``dist`` créer au préalable depuis webstorm et la déposer sur le bureau du NUC.

## Désactivation defender
Marche à suivre pour désactiver windows defender sans qu'il ne se réactive à chaque redémarrage du PC :  
- cliquez simultanément ``Win + R`` puis tapez ``msconfig``, sous l'onglet ``démarrer`` -> options de démarrage -> cochez Démarrage sécurisé -> minimal puis redémarrez le PC
- Une fois en mode sans échecs lancez un terminal de commande en administrateur et écrivez la commande suivante : ``REG ADD "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\WinDefend" /v "DependOnService" /t REG_MULTI_SZ /d "RpcSs\0DISABLED" /f``.
- Une fois la commande réussie, retournez dans ``msconfig``, décochez le démarrage sécurisé et redémarrez l'ordinateur.
- Pour vérifier que la manipulation a bien marché : Ouvrez le registre ``Win + R`` -> ``regedit`` et allez à : ``HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\WinDefend``. Vérifiez que la valeur ``DependOnService`` contient bien ``RpcSs`` et ``DISABLED``.

# Installation et configuration Router
D'abord on commence par reset le router avec le bouton derrière. Ensuite, on le connecte à un PC avec un câble RJ45. Sur le PC, il faut changer l'adresse IP de la carte ethernet en "192.168.88.x", ouvrir un navigateur et chercher l'adresse IP suivante : ``192.168.88.1``.
Une fois sur l'interface web du router (``Rtopuitzerrt``), il faut changer son adresse IP en allant dans l'onglet network -> interface -> lan -> edit et mettre ``172.16.1.1`` avec ``255.255.0.0`` en masque. Ensuite, on save puis save and apply et il faut rechanger l'adresse IP de la carte ethernet du PC en ``172.16.1.x`` pour pouvoir se reconnecter avec la bonne adresse IP dans le navigateur et valider les changements sur l'interface. Après avoir changer l'adresse IP dans network -> DHCP/DNS il faut désactiver le DHCP sur l'interface. Ensuite, dans network -> wireless -> premier SSID il faut changer le nom du SSID en ``Mailfishing``, mettre le wifi en WPA2 et mettre le nouveau mdp (``Weiofgio``).

# Installation et création Virus
Comme virus nous allons utiliser le logiciel appelé Quasar, pour l'installer il faut se rendre sur github et télécharger le fichier .zip (defender va peut-être bloquer le téléchargement) : ``https://github.com/quasar/Quasar/releases``. Une fois le fichier téléchargé, il faut l'extraire pour pouvoir ensuite lancer l'exécutable Quasar. Au premier démarrage quasar va demander une clé d'authentification qu'il faudra créer et enregistrer sur le PC.  
Une fois le logiciel démarré, cliquez sur "builder" et créez l'exécutable du virus avec les options suivantes :  
- host -> ``172.16.1.10`` -> add -> port : 4782  
<img width="535" height="455" alt="AddHost" src="https://github.com/user-attachments/assets/0d9dee3b-d6c2-478a-a9e4-7bc371f319a9" />  

- cochez ``install client``, ``set file attributes to hidden``, ``get subdir attributes to hidden``  
<img width="536" height="449" alt="InstallSettings" src="https://github.com/user-attachments/assets/100fb6a0-7248-4a00-bffe-16ef055f76a3" />  

- ``Enable keyboard logging`` -> ``set directory attributes to hidden``.  
<img width="531" height="448" alt="MonitoringSettings" src="https://github.com/user-attachments/assets/9d91e84d-4bad-44e7-b252-adcbba496935" />  

Une fois ces options cochées on peut cliquer sur ``build client`` qui va créer un exécutable ``client.exe``.  
Après avoir créé l'exécutable il ne reste plus qu'à le transférer sur la machine victime.