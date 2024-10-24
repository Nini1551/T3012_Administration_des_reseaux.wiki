Laboratoire réalisé par HUYBRECHTS Louis (Nini1551), NOPPE Hugo (NoppeHugo) et VERBIEST Mateo (Correba)
  
# Présentation du laboratoire
Dans le cadre de ce cours de laboratoire, vous allez découvrir, entre autres, le produit « Proxmox Virtual Environment ». Il s'agit d'un hyperviseur, également appelé solution de virtualisation "bare metal". Un hyperviseur de type 1, ou "bare metal", est un logiciel qui s'exécute directement sur le matériel physique d'un serveur, sans système d'exploitation intermédiaire, pour gérer et créer des machines virtuelles.  
  
Pour faire ceci, nous devrons tout d'abord installer une VM Proxmox afin de réaliser le laboratoire. Ensuite, nous devrons paramétrer, via une machine distante, un hyperviseur afin d'accueillir 3 VMs. Enfin, nous paramétrons celles-ci : une VM connectée à un réseau 1 (VM1) ; une VM connectée à un réseau 2 (VM2) ; une VM qui fait routeur entre les deux réseaux 1 et 2 et qui est elle-même connectée à Internet. Le but final du laboratoire demeure que les VM 1 et 2 puissent communiquer entre elles et avec Internet.

<img src="https://github.com/user-attachments/assets/c0554eef-a371-4ce9-9aaf-ee3de2adc547" width="700"/>

# Installation de Proxmox
Il faut tout d'abord se connecter sur le bureau des hyperviseurs Proxmox via le lien suivant : https://hyp-02.lssystem.be (Nous avons choisi l'hyperviseur 02 car nous sommes le groupe 23. Une telle technique permet de ne pas embouteiller un seul hyperviseur). Notre nom d'utilisateur est **stu23** et le mot de passe par défaut est **Test1234** et le royaume (realm) 'Proxmox VE authentication server'. Une fois connecté, il est possible, et vivement conseillé, de changer le mot de passe, ce qui a été fait immédiatement.  
  
Nous accédons ensuite à la console d'une VM (4231) en l'allumant (clic droit > Start) et en se dirigeant vers l'onglet "Console". Nous y choisissons l'installation via GUI afin d'être aider le plus possible. Puisque nous allons passer par des VMs Debian peu demandante en ressources, nous allouons à cette VM un disque de 8Go. Comme IP, nous lui fournissons l'adresse privée de classe B 172.16.0.23/24. Pour plus de facilité à la distribution des adresses IP, il est intéressant de donner au 8 derniers bits de l'adresse IP la valeur du numéro du groupe. La passerelle globale des groupes est ainsi le 172.16.0.1 (Nous ignorons comment s'est organisé le groupe 1). Notre résolveur DNS est le résolveur public 1.1.1.1 géré par CloudFlare qui offre une solution rapide et privée pour la navigation sur Internet sans revendre les données des utilisateurs à des annonceurs. Le FQDN choisit est le hyp-stu-GID232.ephec.lab. Le numéro 232 a été choisit car il concatène le numéro de groupe 23 et l'hyperviseur 2 utilisé. Proxmox, à l'installation, propose de lier une interface à un pont qu'il connecte directement à Internet (vmbr0). Nous avons défini comme interface l'interface 'ens18'. Le message annonçant un espace de stockage faible peut être ignoré : nous n'allons pas demander de larges ressources, uniquement des VMs Debian. 
  
L'installation faite, il nous suffit d'y définir un mot de passe et de le confirmer. Il nous faut, aussi définir un mot de passe propre à la machine distante (root@pam > Password). Nous pouvons ensuite nous connecter, via machine distante, à notre VM.

# Mise en place de l'hyperviseur interne et préparation à l'accueil des VMs
Tout d'abord, il nous faut nous connecter à la machine distante de l'EPHEC liée à l'hyperviseur 2 : la machine **193.190.65.82** sur le port **33892**. Pour ce faire, sur l'OS Windows 11, il est nécessaire de recherche dans le menu des logiciels "Connexion Bureau à distance" et d'y entrer la machine viser ainsi que le numéro de port **193.190.65.82:33892**. Pour se connecter à la machine distante, il faut passer par le nom d'utilisateur préalable (**stu23**), le mot de passe préalablement défini et le royaume (realm) 'Linux PAM standard authentication'.  
  
Depuis la machine distante, nous nous connectons sur le GUI du Proxmox (port 8006) juste installé via l'utilisateur 'root' et le mot de passe fraichement défini. Afin de faciliter la visualisation des différents éléments, nous avons décidé de configurer notre vue sur "Folder View" afin de bien séparer l'hyperviseur, des réseaux et des VMs. Nous avons ensuite défini 2 nouveaux réseaux sous forme de ponts Linux (**vmbr1** et **vmbr2**) qui sera rajoute au réseau prédéfini **vmbr0** qui permet une connexion facilitée des VMs vers Internet. Les paramètres de ces réseaux sont laissés par défaut. Pour appliquer ces changement il est nécessaire de sélectionner "Apply Configuration".  
  
Afin de créer un hyperviseur pour gérer nos futures VMs, il est nécessaire de créer un volume ZFS (Disks > ZFS > Create ZFS) en RAID 1 avec les deux disques disponibles (16Go d'espace disponible). Un disque en RAID 1 consiste en un disque entièrement dupliqué dans un autre afin de limiter les dégâts en cas de perte de données. Il a malheureusement le défaut de diviser par deux l'espace de stockage disponible. Il est ensuite nécessaire de télécharger une image d'OS pour nos VMs. Etant donné la faible capacité de stockage, nous utilisons la version 'net install' de Debian. Une fois prêt à installer l'image (stockage 'local > ISO Images > Download from URL), Proxmox propose un outil pour télécharger directement une image depuis une URL. Nous vous conseillons donc d'y copier ce lien [ci](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.7.0-amd64-netinst.iso) et de confirmer le téléchargement. Nous pouvons maintenant passer à l'installation des VMs  
  
# Installation des VMs

Une fois l'hyperviseur préparé, toujours sur la machine distante, nous allons créer 3 VMs (Create VM). La première, d'identifiant 100, est nommée VM0. C'est celle qui sera connecté au vmbr0 et, donc, aux 2 autres VMs ainsi qu'à Internet. Les 2 autres, respectivement d'identifiant 101 et 102, sont nommées VM1 et VM2. Elles sont chacune connectées à leur réseau, vmbr1 pour la VM1 et vmbr2 pour la VM2. Pour chacune des VMs, il est nécessaire de la nommer, de lui donner l'image Debian 12 préalablement téléchargée comme base, de lui fournir 4Go de stockage et de lui donner son réseau respectif (vmbr0 pour VM0 ; vmbr1 pour VM1 ; vmbr2 pour VM2). Nous avons décidé d'assigner 4Go par mot de passe pour avoir du stockage de côté en cas d'erreur ou si nous devons créer plusieurs autres VMs. Nous n'utilisons donc, pour le moment, que 12Go sur les 16 disponibles. Nous ne pouvons assigner qu'un seul pont par VMs à la création de celle-ci. C'est pourquoi nous n'assignons que le réseau 'vmbr0' à VM0. Les autres réseaux devront être assignés manuellement via l'outil Proxmox par la suite (100(VM0) > Hardware > Add > Network Device).  

Il est ensuite nécessaire de démarrer une à une chaque VM afin de procéder à l'installation de Debian 12 sur chacune d'elle. Pour plus de facilités, nous allons à chaque fois procéder à l'installation via GUI. Attention, nous n'avons que 30 secondes pour choisir le type d'installation, après ce délai l'installateur a tendance à se bloquer. Notre solution a été de supprimer la VM de la recréer en répétant le procédé ci-dessus. La manipulation suivante est la même, à quelques étapes près, pour chaque VM. Nous allons donc ne l'expliquer qu'une fois ici et préciser quand les changement doivent être fait pour chaque VM. Toutefois, il est préférable de commencer par installer la VM0 et de configurer ses passerelles ainsi que sa NAT (voir la suite de la démonstration) avant d'installer les VM1 et VM2. En effet, puisqu'elle est la seule à directement être connecté à Internet via vmbr0, la VM0 sera la seule à avoir accès à l'outil d'installation 'apt'. En installant directement les 2 autres VMs, il sera plus facile de les effacer et de les réinstaller après avoir configuré la connexion réseau à l'aide de VM0 que de trouver un moyen de télécharger manuellement depuis les VMs. Ce point étant expliqué, continuons.  
   
Une fois l'installation GUI de Debian 12 lancée, nous avons choisi de sélectionner le clavier belge (Français > Belgique > Belge). Nous avons bien dû faire la sélection précédente avec la souris. Le clavier QWERTY, par défaut, étant très différents de l'AZERTY, il faut au plus éviter de faire une bêtise au risque de se retrouver avec un clavier birman. Nous sélectionnons ensuite la configuration manuelle du réseau. Il nous est ensuite demandé de sélectionner une adresse IP et une passerelle par défaut. Nous avons décidé d'une norme particulière : la VM0 aurait comme adresse le 127.16.0.123/24 et la passerelle 127.16.0.1 ; la VM1 l'adresse 172.16.1.123/24 et la passerelle 172.16.1.1 ; la VM2 l'adresse 172.16.2.123/24 et la passerelle 172.16.2.1. A noter que les passerelles des VM1 et VM2 seront les adresses de la VM0 sur, respectivement, les réseaux vmbr1 et vmbr2. L'adresse de résolveur choisie est celle publique de CloudFlare, 1.1.1.1.  
  
Nous avons ensuite  choisi comme nom complet des utilisateurs des VM le nom de la dite VM (par exemple, VM0 pour la VM0). A la suite, nous sélectionnons le nom de domaine 'formation.lab' qui est très présent au sein du cursus de Technologies de l'informatique à l'EPHEC. Il est ensuite nécessaire, pour chaque VM, de choisir un mot de passe administrateur et de créer un utilisateur et un mot de passe. Comme identifiant, puisque les majuscules ne sont pas admises, nous avons choisi le nom complet en minuscule (par exemple, vm0 pour la VM0). Nous avons ensuite désigné un mot de passe propre à chaque utilisateur.  
  
Nous devons ensuite paramétrer le partitionnement des disques. Pour ce faire, nous sélectionnons le partitionnement assisté où l'ensemble du disque est utilisé. Nous choisissons de tout contenir dans une unique partition pour ensuite terminer le partitionnement et appliquer les modifications. Il est important de bien formater l'ensemble des partitions. Pour soucis de légèreté, nous avons choisi de refuser l'analyse des supports dinstallation. Il nous est encore demandé de nous localiser en Belgique pour la bonne installation des paquets. Suite à une erreur dans la gestion de l'image miroir (RAID1), nous avons décidé de passer cette heure ('Revenir en arrière') et de continuer sans miroir. Puisque nous n'utiliserons pas cette VM comme interface usuelle, nous refusons l'étude statistique. Enfin, nous acceptons le programme de démarrage GRUB et nous l'installons dans un répertoire propre (*/dev/sda*) . Nous pouvons maintenant nous connecter aux VMS via l'utilisateur propre créer pour chacun d'eux.  
  
La VM0 étant installée, il est maintenant nécessaire de définir ses interfaces et d'y créer une NAT pour garantir la connexion avec les autres VMS. Après avoir vérifié l'adresse IP prédéfinie (`ip a`) et la connexion avec Internet (`ping 1.1.1.1`), nous nous dirigeons vers le fichier d'interface (etc/network/interfaces) afin d'y ajouter les interfaces liées aux réseaux vmbr1 et vmbr2 et de le compléter comme suit :  
```  
# This file describes the network interfaces available on your system  
# and how to activate them. For more information, see interfaces (5) .  
source /etc/network/interfaces.d/*  
  
# The loopback network interface  
auto lo  
iface lo inet loopback  
  
# The primary network interface  
allow-hotplug ens18  
iface ens18 inet static  
  address 172.16.0.123/24  
  gateway 172.16.0.1  
  # dns-* options are implemented by the resolvconf package, if installed  
  dns-nameservers 1.1.1.1  
  dns-search formation.lab  
  
allow-hotplug ens19    
iface ens19 inet static  
  address 172.16.1.1/24  
  
allow-hotplug ens20  
iface ens20 inet static  
  address 172.16.2.1/24  
```     
  
Après avoir vérifié les passerelles fraichement définies (`ping 127.16.1.1` et `ping 127.16.2.1`), il faut maintenant définir la NAT. Pour exécuter une NAT manuellement en Debian 12, il est nécessaire d'installer **iptables** qui fera office de pare-feu stateless (`apt-get install iptables`). Nous appliquons ensuite la liste d'accès via la ligne suivante :  
`iptables -t nat -A POSTROUTING -o ens18 -j MASQUERADE`  
* `-t nat` : Le type de requête requis détermine une NAT
* `-A POSTROUTING` : Permet le changement de l'adresse IP d'expédition du paquet et permet ainsi d'envoyer un paquet d'un réseau privé vers un réseau publique.
* `-o ens18` : La sortie sera l'interface 'ens18' qui correspond à notre pont 'vmbr0'.
* `-j MASQUERADE` : Dans le cas où la VM0 ne sait pas quoi faire d'un paquet, elle l'envoie d'office vers la sortie, soit, ici, Internet (vmbr0)
    
Pour garantir, la permanence de cette commande et ne pas devoir la retaper à chaque fois, il est nécessaire d'installer la persistance de iptables (`apt install iptables-persistent`) et appliquer les changements. Enfin, il suffit d'activer le routage. Pour ce faire, il faut modifier le fichier de configuration du système (/etc/sysctl.conf) et décommenter la ligne suivante :  
`net.ipv4.ip_forward = 1`  
Celle-ci active le suivi des paquets en IPv4, qu'on utilise ici. Il suffit, pour terminer, d'appliquer les changements (`sysctl -p`).
  
Afin de vérifier que la NAT est bien configurée, nous devons maintenant installer les VM1 et VM2 puis vérifier les connexions entre elles (`ping 127.16.1.123` et `ping 127.16.2.123`) et la connexion avec Internet (`ping 1.1.1.1`). Si  ces vérifications se concrétisent, le laboratoire est terminé.