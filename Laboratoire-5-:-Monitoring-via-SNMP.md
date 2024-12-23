Laboratoire réalisé par HUYBRECHTS Louis (Nini1551), NOPPE Hugo (NoppeHugo) et VERBIEST Mateo (Correba)

# Présentation du laboratoire
Dans le cadre de ce cours de laboratoire, nous allons devoir mettre en place un service de monitoring sur notre cluster. Pour ce faire, nous allons utiliser le protocole de monitoring SNMP via le logiciel LibreNMS qui est un logiciel open-source permettant le monitoring en GUI. Pour considérer ce laboratoire comme terminé, nous devrons configurer nos deux hyperviseurs clusterisés sur l'interface LibreNMS est observé, via le logiciel de visualisation de trames, WireShark.  

# Préambule
Avant d'installer notre gestionnaire de monitoring, il est nécessaire mettre en place une machine virtuelle (VM) avec une interface graphique, pour plus de facilités. Nous avons opté pour l'image Debian 12 "bookworm" qui a l'avantage d'être légère et d'avoir une interface graphique. Pour installer notre VM, nous avons suivi [la procédure déjà vue lors d'un laboratoire précédent](https://github.com/Nini1551/T3012_Administration_des_reseaux/wiki/Laboratoire-1-:-Installation-et-d%C3%A9couverte-de-l%E2%80%99hyperviseur-Proxmox#installation-des-vms) en utilisant l'iso [debian-12.8.0-amd64-netinst.iso](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.8.0-amd64-netinst.iso).  

# Mise en place de LibreNMS
Nous avons décidé d'installer LibreNMS sur une Machine Virtuelle Debian 12.0. Nous avons décidé, pour plus d'isolation et d'évolutivité en cas de soucis, nous avons décidé de passer par l'image docker `librenms` basée sur les images `alpine` et `nginx`. Pour cela, il faudra donc installer le logiciel Docker sur la VM.

## Installation de Docker
Pour installer Docker Engine sur une VM Debian 12, il est d'abord nécessaire de s'assurer qu'aucun conflit est préalablement présent, ce qui n'est pas notre cas puisque la VM est, d'origine, vide. Néanmoins, voici la commande qui permet de désinstaller tous les logiciels pouvant poser problèmes à l'installation de Docker Engine :  
`for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do sudo apt-get remove $pkg; done`  
Il s'agit de packages non-officiels ou désuets pouvant entrer en conflit avec Docker.  
    
Nous allons, tout d'abord mettre en place le répertoire Docker via `apt` : 
* En mettant en place les différentes clés GPG officielles de Docker. Le chiffrement GPG permet de protéger vos données à l'aide d'un système de paires de clés publique-privée qui respectent la spécification OpenPGP :  
```
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```
* En ajoutant le répertoire aux source du gestionnaire de téléchargements `apt` :  
```
# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```  
  
Il est ensuite nécessaire de télécharger la version la plus récente de Docker Engine :  
`sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`  
  
Afin de vérifier que docker est bien installé, il suffit lancer l'image par défaut `hello-world` afin de s'assurer de son bon fonctionnement.  
`sudo docker run hello-world`  
  
![image](https://github.com/user-attachments/assets/0583f046-8c7e-4b6c-a71b-1b327917b8e6)  
  
Il ne faut ensuite pas oublier de supprimer l'image qui n'est plus nécessaire.  
`sudo docker rmi hello-world`  
  
Docker Engine est maintenant bien installé sur notre VM Debian 12.0.  

## Installation de LibreNMS via Docker
Tout d'abord, la documentation complète de l'image docker `librenms` est disponible sur le [GitHub dédié](https://github.com/librenms/docker).  
  
Une fois que nous avons installer Docker Engine sur notre VM, comme vu précédemment, nous devons décompresser les fichiers de composition de l'image et accéder au répertoire de configuration de notre image :  
```
mkdir librenms
cd librenms
wget https://github.com/librenms/docker/archive/refs/heads/master.zip
unzip master.zip
cd docker-master/examples/compose
```

Via le fichier `compose.yml`, nous pouvons configurer l'intégralité de notre image. De notre coté, nous n'allons modifier que certaine chose : 
* La configuration des bases de données via un fichier d'environnement `.env` :  
```
MYSQL_DATABASE = [INSERER NOM DE LA DB]
MYSQL_USER = [INSERER NOM D'UTILISATEUR]
MYSQL_PASSWORD = [INSERER MOT DE PASSE]
```
* Notre Time Zone, toujours dans le fichier d'environnement :  
`TZ = Europe/Brussels`
* Au choix, un numéro de port sur lequel se déploiera LibreNMS. Il est modifiable dans le `compose.yml` dans la partie `service/librenms/ports/published`. Par défaut il est sur 8000. Nous avons décidé de garder cette valeur.  
  
Il ne reste plus qu'à lancer le conteneur Docker en mode daemon :  
`sudo docker compose -f compose.yml up -d`  
  
Pour vérifier le bon fonctionnement, nous pouvons maintenant directement accéder à libreNMS via une interface web et l'URL locale `http://127.0.0.1:8000`. Il nous ait alors demandé de configurer nos logins. Nous avons défini notre nom d'utilisateur sur 'admin'.  
  
![librenms-create-admin](https://github.com/user-attachments/assets/2aad76ee-6bcd-49b7-b4a8-094ccc0024f7)  
  
Nous avons ensuite décrété nos préférences sur l'utilisation du dark mode. Puisque nous avons ici une utilisation éducative du logicielle, nous avons décidé de ne pas envoyer nos rapports d'usage et d'erreur.  
  
![librenms-setup-complete](https://github.com/user-attachments/assets/b34486c6-e7e2-4513-8fa4-7ad1a3babe05)  
  
Maintenant que LibreNMS est bien en place, il faut le configurer.
  
# Configuration et Monitoring des hyperviseurs

LibreNMS sera notre logiciel de monitoring. Celui-ci se base sur le protocole SNMP qui permet, entre autre, aux administrateurs de surveiller les performances des appareils et d'apporter des modifications aux appareils réseau afin que les données se déplacent plus efficacement dans le réseau. En bref, il s'agit du principal protocole de monitoring. Comme tout protocole, il a ses spécificités et ses concepts a bien comprendre.  
  
L'**OID**, ou **Object Identifier**, est un ID qui représente une variable géré dans un composant réseau (comme un routeur, un switch ou un serveur). par exemple, l'OID `1.3.6.1.2.1.1.5.0` correspond, en général, à un nom d'appareil. Les OIDs sont organisés de manière hiérarchique qui permet de les catégoriser.   
   
Le **MIB**, ou **Management Information Base**, est une base de données qui décrit les composants réseaux accessibles via SNMP et leurs OIDs. En général, il est préférable d'utiliser un MIB standardisé (comme MIB-II) pour fonctionner sur le plus d'équipements possibles. Pour des fonctionnalités spécifiques, il existe des MIB propriétaires, comme par Cisco, qui peuvent être fournis par les fabricants.    
    
Les **SNMP Traps** sont des notifications par un agent SNMP à un gestionnaire pour signaler un événement (comme une panne, un changement d'état, un overload, ...). Contrairement aux requêtes SNMP, il s'agit de messages spontanés qui permet une surveillance passive en temps réel. Le trafic réseau est réduit puisque il n'y a pas de requêtes fréquentes.  
  
En SNMP, le **Community** est un texte qui agit comme une clé mot de passe afin de déterminer les permissions d'accès aux services SNMP. Le principal problème de SNMP venait du fait que cette clé, pour les versions 1 et 2 de SNMP, était en clair et qu'il n'y avait aucun chiffrement des requêtes et des traps.  
  
Par facilité d'installation nous allons utiliser la version 2 de SNMP. Pourtant la 3e version existe, **SNMPv3**, et amène avec elle pour particularité de principalement améliorer la sécurité et mettre en place le chiffrement via les protocoles MD5 et SHA et l'algorithme AES. Il met en place, via OID, un modèle basé sur des utilisateurs et des groupes via des niveaux d'accès. L'intégrité des messages est maintenant vérifié, que chaque message n'a pas été modifié en transit.  
  
## Ajout d'un appareil sur LibreNMS
Afin d'observer notre réseau, nous allons configurer sur libreNMS nos 2 ProxMoxs. Ainsi, en cas de problèmes ou d'arrêt des réseaux, nous aurons facilement vent du problème. Pour ce faire, il faut ajouter un nouvel appareil (Devices > Add Device).  
  
![image](https://github.com/user-attachments/assets/59a416f3-a542-4202-9a5f-26599b1f0efd)  
  
Nous ajoutons le premier hyperviseur "hyp-stu-232" en insérant son adresse IP (172.16.0.23), en activant le service SNMP, en sélectionnant la dernière version 2 disponible, en appliquant le mode d'association de port "ifIndex". Le community est ici laissé en public, comme le réseau est privé et uniquement géré par nous dans un cadre éducatif et l'addition de force est désactivé : il est nécessaire que SNMP performe des vérifications pour plus de sécurité. "ifIndex" est le mode d'association de port par défaut et est représente la persistance d'index d'interface. Le RFC1213 (MIB2) définit un "ifIndex" initial comme suit :  
*Chaque interface est identifiée par une valeur unique de l'objet ifIndex, et la description de ifIndex limite sa valeur comme suit : Sa valeur est comprise entre 1 et la valeur de ifNumber. La valeur de chaque interface doit rester constante au moins d'une réinitialisation du système de gestion de réseau de l'entité à la réinitialisation suivante.*   
  
![image](https://github.com/user-attachments/assets/fca67794-f3ea-4d9a-b892-de9f473a2f7e)  
  
Nous avons ensuite procédé à la même manœuvre pour l'hyperviseur "hyp-stu-223" avec sa propre adresse (172.16.0.223).  
  
![image](https://github.com/user-attachments/assets/8475623e-58bb-4575-8510-2470ad413492)  
  
Via la page d'accueil (Overview), nous pouvons maintenant observer le monitoring de nos hyperviseurs.     
  
![image](https://github.com/user-attachments/assets/dc93cb22-f919-4ceb-b66f-e62dacc2da44)  
  
En cliquant sur l'hyperviseur, on peut ainsi observer des informations plus précises en temps réel.  
  
![image](https://github.com/user-attachments/assets/d88b02c1-cce1-4ca4-8c39-887e5860902d)  
  
# Vérification et Conclusion

Afin de vérifier la bonne mise en pace de notre service monitoring LibreNMS, il suffit d'observer les requêtes de nos hyperviseurs via un logiciel de visualisation comme [Wireshark](https://www.wireshark.org/) que nous allons utiliser ici.  
  
Nous observons, via un filtre dédié, qu'il y a bien des requêtes SNMP entrantes (de 10.23.1.50, soit notre LibreNMS, vers l'hyperviseur, soit 172.16.0.23) ou sortantes (de l'hyperviseur vers notre LibreNMS).  
  
![image](https://github.com/user-attachments/assets/2fe73cc8-7a6a-4498-9f00-183e881b5a7c)  
  
En observant plus précisément la requête,nous observons bien l'aplication concret de SNMP via, dans ce cas-ci, une requête 'get-response'. Nous observons aussi différents OID comme `1.3.6.1.6.3.10.2.1.3.0` ou `1.3.6.1.2.1.25.1.1.0`.  
  
![image](https://github.com/user-attachments/assets/132ebf21-6f76-4ada-b4a6-53419b1a2575)  
  
Notre service est donc bien fonctionnel.  

# Bibliographie
* https://www.alma.fr/nos-activites/systemes-et-reseaux/solutions/librenms-supervision-infrastructure/
* https://docs.librenms.org/Installation/Docker/
* https://experienceleague.adobe.com/fr/docs/control-panel/using/instances-settings/gpg-keys-management#:~:text=Le%20chiffrement%20GPG%20permet%20de,qui%20respectent%20la%20sp%C3%A9cification%20OpenPGP.
* https://docs.docker.com/engine/install/debian/
* https://github.com/librenms/docker
* https://www.linode.com/docs/guides/installing-librenms/
* https://www.solarwinds.com/resources/it-glossary/snmp-traps
* https://www.cisco.com/c/fr_ca/support/docs/ip/simple-network-management-protocol-snmp/28420-ifIndex-Persistence.html
