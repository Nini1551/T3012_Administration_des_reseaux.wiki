Laboratoire réalisé par HUYBRECHTS Louis (Nini1551), NOPPE Hugo (NoppeHugo) et VERBIEST Mateo (Correba)
  
# Présentation du laboratoire
Dans le cadre de ce cours de laboratoire, vous allez découvrir, entre autres, le produit « Proxmox Virtual Environment ». Il s'agit d'un hyperviseur, également appelé solution de virtualisation "bare metal". Un hyperviseur de type 1, ou "bare metal", est un logiciel qui s'exécute directement sur le matériel physique d'un serveur, sans système d'exploitation intermédiaire, pour gérer et créer des machines virtuelles.  
  
Pour faire ceci, nous devrons tout d'abord installer une VM Proxmox afin de réaliser le laboratoire. Ensuite, nous devrons paramétrer, via une machine distante, un hyperviseur afin d'accueillir 3 VMs. Enfin, nous paramétrons celles-ci : une VM connectée à un réseau 1 (VM1) ; une VM connectée à un réseau 2 (VM2) ; une VM qui fait routeur entre les deux réseaux 1 et 2 et qui est elle-même connectée à Internet. Le but final du laboratoire demeure que les VM 1 et 2 puissent communiquer entre elles et avec Internet.

<img src="https://github.com/user-attachments/assets/c0554eef-a371-4ce9-9aaf-ee3de2adc547" width="700"/>

# Installation de Proxmox
Il faut tout d'abord se connecter sur le bureau des hyperviseurs Proxmox via le lien suivant : https://hyp-02.lssystem.be (Nous avons choisi l'hyperviseur 02 car nous sommes le groupe 23. Une telle technique permet de ne pas embouteiller un seul hyperviseur). Notre nom d'utilisateur est **stu23** et le mot de passe par défaut est **Test1234** et le royaume (realm) 'Proxmox VE authentication server'. Une fois connecté, il est possible, et vivement conseillé, de changer le mot de passe, ce qui a été fait immédiatement.  
  
Nous accédons ensuite à la console d'une VM (4231) en l'allumant (clic droit > Start) et en se dirigeant vers l'onglet "Console". Nous y choisissons l'installation via GUI afin d'être aider le plus possible. Puisque nous allons passer par des VMs Debian peu demandante en ressources, nous allouons à cette VM un disque de 8Go.  
  
![image](https://github.com/user-attachments/assets/d88f9c8c-34cf-4dbd-bfa9-9102cd43bb43)  
  
Nous sélectionnons comme fuseau horaire de se calibrer sur notre localisation : la Belgique.  
   
![image](https://github.com/user-attachments/assets/0c0897f5-afbd-4313-ad22-85ecfdba9179)  
  
Comme IP, nous lui fournissons l'adresse privée de classe B 172.16.0.23/24. Pour plus de facilité à la distribution des adresses IP, il est intéressant de donner au 8 derniers bits de l'adresse IP la valeur du numéro du groupe. La passerelle globale des groupes est ainsi le 172.16.0.1 (Nous ignorons comment s'est organisé le groupe 1). Notre résolveur DNS est le résolveur public 1.1.1.1 géré par CloudFlare qui offre une solution rapide et privée pour la navigation sur Internet sans revendre les données des utilisateurs à des annonceurs. Le FQDN choisit est le hyp-stu-GID232.ephec.lab. Le numéro 232 a été choisit car il concatène le numéro de groupe 23 et l'hyperviseur 2 utilisé.  
  
![image](https://github.com/user-attachments/assets/b7e5f122-b403-4c4f-8c98-7ae96c0b7864)  
  
Proxmox, à l'installation, propose de lier une interface à un pont qu'il connecte directement à Internet (vmbr0). Nous avons défini comme interface l'interface 'ens18'. Le message annonçant un espace de stockage faible peut être ignoré : nous n'allons pas demander de larges ressources, uniquement des VMs Debian. 
  
L'installation faite, il nous suffit d'y définir un mot de passe et de le confirmer. Il nous faut, aussi définir un mot de passe propre à la machine distante (root@pam > Password). Nous pouvons ensuite nous connecter, via machine distante, à notre VM. 

Afin de garantir le bon fonctionnement du serveur Proxmox durant l'élaboration des laboratoires, il est nécessaire de configurer la machine en console. Nous supprimons d'abord le contenu de "/etc/apt/sources.list.d/*" (`rm -r /etc/apt/sources.list.d/*`) pour le remplacer par le contenu du ci-dessous :   /etc/apt/sources.list (`nano /etc/apt/sources.list`) :  
```
deb http://ftp.debian.org/debian bookworm main contrib
deb http://ftp.debian.org/debian bookworm-updates main contrib
# Proxmox VE pve-no-subscription repository provided by proxmox.com,
# NOT recommended for production use
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
# security updates
deb http://security.debian.org/debian-security bookworm-security main contrib
```  
Nous sauvegardons ensuite et quittons le mode d'édition (Ctrl+O > Ctrl+X).  

# Mise en place de l'hyperviseur interne et préparation à l'accueil des VMs
Tout d'abord, il nous faut nous connecter à la machine distante de l'EPHEC liée à l'hyperviseur 2 : la machine **193.190.65.82** sur le port **33892**. Pour ce faire, sur l'OS Windows 11, il est nécessaire de recherche dans le menu des logiciels "Connexion Bureau à distance" et d'y entrer la machine viser ainsi que le numéro de port **193.190.65.82:33892**. Pour se connecter à la machine distante, il faut passer par le nom d'utilisateur préalable (**stu23**), le mot de passe préalablement défini et le royaume (realm) 'Linux PAM standard authentication'.  
  
Depuis la machine distante, nous nous connectons sur le GUI du Proxmox (port 8006) juste installé via l'utilisateur 'root' et le mot de passe fraichement défini. Afin de faciliter la visualisation des différents éléments, nous avons décidé de configurer notre vue sur "Folder View" afin de bien séparer l'hyperviseur, des réseaux et des VMs. Nous avons ensuite défini 2 nouveaux réseaux sous forme de ponts Linux (**vmbr1** et **vmbr2**) qui sera rajoute au réseau prédéfini **vmbr0** qui permet une connexion facilitée des VMs vers Internet. Les paramètres de ces réseaux sont laissés par défaut. Pour appliquer ces changement il est nécessaire de sélectionner "Apply Configuration".  
  
Afin de créer un hyperviseur pour gérer nos futures VMs, il est nécessaire de créer un volume ZFS (Disks > ZFS > Create ZFS) en RAID 1 avec les deux disques disponibles (16Go d'espace disponible). Un disque en RAID 1 consiste en un disque entièrement dupliqué dans un autre afin de limiter les dégâts en cas de perte de données. Il a malheureusement le défaut de diviser par deux l'espace de stockage disponible. Il est ensuite nécessaire de télécharger une image d'OS pour nos VMs. Etant donné la faible capacité de stockage, nous utilisons la version 'net install' de Debian. Une fois prêt à installer l'image (stockage 'local > ISO Images > Download from URL), Proxmox propose un outil pour télécharger directement une image depuis une URL. Nous vous conseillons donc d'y copier ce lien [ci](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.7.0-amd64-netinst.iso) et de confirmer le téléchargement. Nous pouvons maintenant passer à l'installation des VMs  
  
# Installation des VMs
Une fois l'hyperviseur préparé, toujours sur la machine distante, nous allons créer 3 VMs (Create VM). La première, d'identifiant 100, est nommée VM0. C'est celle qui sera connecté au vmbr0 et, donc, aux 2 autres VMs ainsi qu'à Internet. Les 2 autres, respectivement d'identifiant 101 et 102, sont nommées VM1 et VM2. Elles sont chacune connectées à leur réseau, vmbr1 pour la VM1 et vmbr2 pour la VM2.  
Pour chacune des VMs, il est nécessaire de la nommer;  
![379340191-b35002f8-bbcc-4401-9821-354480c80538](https://github.com/user-attachments/assets/148ce24f-ea15-40a1-8fb4-a1deec7a6fa2)  
  
de lui donner l'image Debian 12 préalablement téléchargée comme base;  
  
![379341228-b8f1d7f9-631e-47b2-aa02-af72d7de3f49](https://github.com/user-attachments/assets/cdf615ef-a304-467d-aa55-a01230f8bfed)  
    
de lui fournir 4Go de stockage;  
  
![379341860-4755a4ff-fc6f-4ffa-abc9-ad4216e0b43c](https://github.com/user-attachments/assets/d192d9c3-1239-408b-b660-091ed5778515)  
  
de lui donner son réseau respectif (vmbr0 pour VM0 ; vmbr1 pour VM1 ; vmbr2 pour VM2)  
  
![379343074-46f687c1-1665-4e41-a01a-848ce6c2a153](https://github.com/user-attachments/assets/c41180e7-b223-45f0-8170-b440fd465be0)  
  
Nous avons décidé d'assigner 4Go par mot de passe pour avoir du stockage de côté en cas d'erreur ou si nous devons créer plusieurs autres VMs. Nous n'utilisons donc, pour le moment, que 12Go sur les 16 disponibles. Nous ne pouvons assigner qu'un seul pont par VMs à la création de celle-ci. C'est pourquoi nous n'assignons que le réseau 'vmbr0' à VM0. Les autres réseaux devront être assignés manuellement via l'outil Proxmox par la suite (100(VM0) > Hardware > Add > Network Device).  
   
# Installation d'un OS Debian 12

Il est ensuite nécessaire de démarrer une à une chaque VM afin de procéder à l'installation de Debian 12 sur chacune d'elle. Pour plus de facilités, nous allons à chaque fois procéder à l'installation via GUI. Attention, nous n'avons que 30 secondes pour choisir le type d'installation, après ce délai l'installateur a tendance à se bloquer. Notre solution a été de supprimer la VM de la recréer en répétant le procédé ci-dessus. La manipulation suivante est la même, à quelques étapes près, pour chaque VM. Nous allons donc ne l'expliquer qu'une fois ici et préciser quand les changement doivent être fait pour chaque VM. Toutefois, il est préférable de commencer par installer la VM0 et de configurer ses passerelles ainsi que sa NAT (voir la suite de la démonstration) avant d'installer les VM1 et VM2. En effet, puisqu'elle est la seule à directement être connecté à Internet via vmbr0, la VM0 sera la seule à avoir accès à l'outil d'installation 'apt'. En installant directement les 2 autres VMs, il sera plus facile de les effacer et de les réinstaller après avoir configuré la connexion réseau à l'aide de VM0 que de trouver un moyen de télécharger manuellement depuis les VMs. Ce point étant expliqué, continuons.  
  
Une fois l'installation GUI de Debian 12 lancée,  
  
![379344706-0eebe7ce-2ef6-4217-b6e9-1031b414638c](https://github.com/user-attachments/assets/cd1a2ef4-8636-49ae-a43a-12fd768f8d7f)  
  
Nous avons choisi de sélectionner le clavier belge (Français > Belgique > Belge). Nous avons bien dû faire la sélection précédente avec la souris. Le clavier QWERTY, par défaut, étant très différents de l'AZERTY, il faut au plus éviter de faire une bêtise au risque de se retrouver avec un clavier birman.  
![379344779-dd6e97a4-de96-45c8-ae14-f96b8a0f16a4](https://github.com/user-attachments/assets/f2c67d4f-9555-4e00-aa04-58e4fce7c435)  
![379344826-ce937676-4dc5-492f-8d77-afce4e472316](https://github.com/user-attachments/assets/97e467f9-4c8e-43c3-8479-9e40f6137f91)  
![379344891-288cf2fd-d24d-484b-8e19-bc149195b8f9](https://github.com/user-attachments/assets/48046553-3596-4c7f-bf33-dab2dbeca410)  
  
Nous sélectionnons ensuite la configuration manuelle du réseau.  
![image](https://github.com/user-attachments/assets/5b1aca13-215f-450f-a1c4-119ddb4b605a)  
  
Il nous est ensuite demandé de sélectionner une adresse IP et une passerelle par défaut. Nous avons décidé d'une norme particulière : la VM0 aurait comme adresse le 127.16.0.123/24 et la passerelle 127.16.0.1 ; La VM1 l'adresse 172.16.1.123/24 et la passerelle 172.16.1.1 ; la VM2 l'adresse 172.16.2.123/24 et la passerelle 172.16.2.1. A noter que les passerelles des VM1 et VM2 seront les adresses de la VM0 sur, respectivement, les réseaux vmbr1 et vmbr2.  
     
![379346982-247dadaa-480d-4a9a-86f2-709e2401d994](https://github.com/user-attachments/assets/a64248a4-b583-4fb9-bf2f-b9b5f9cd6771)  
![379347656-5a479fe9-25e8-45e5-886e-ddccb9572989](https://github.com/user-attachments/assets/25e26749-95b2-4baa-8085-c5ab2e0816ba)   
  
L'adresse de résolveur choisie est celle publique de CloudFlare, 1.1.1.1.  
  
![379348046-7c45ddf2-61b4-480e-9c44-621c25b282ba](https://github.com/user-attachments/assets/7d1a51ee-dc65-46ff-8e38-8ac1079f420e)  
  
Nous avons ensuite  choisi comme nom complet des utilisateurs des VM le nom de la dite VM (par exemple, VM0 pour la VM0).  
  
![image](https://github.com/user-attachments/assets/ce6d4a38-d1c0-442c-a219-20a3c8316660)  
  
A la suite, nous sélectionnons le nom de domaine 'formation.lab' qui est très présent au sein du cursus de Technologies de l'informatique à l'EPHEC.  
  
![image](https://github.com/user-attachments/assets/9779b489-33e4-4900-a6eb-b386bf7268d4)  
  
Il est ensuite nécessaire, pour chaque VM, de choisir un mot de passe administrateur et de créer un utilisateur et un mot de passe.  
Comme identifiant, puisque les majuscules ne sont pas admises, nous avons choisi le nom complet en minuscule (par exemple, vm0 pour la VM0). Nous avons ensuite désigné un mot de passe propre à chaque utilisateur.   
  
![image](https://github.com/user-attachments/assets/9f546675-900b-4aaa-8ac2-ab907df08670)  
  
Nous devons ensuite paramétrer le partitionnement des disques. Pour ce faire, nous sélectionnons le partitionnement assisté où l'ensemble du disque est utilisé.  
  
![379349975-09b18289-db27-4aaa-9339-3095e0cf1915](https://github.com/user-attachments/assets/e076226a-40fc-4818-8dad-ea977feb37e7)  
  
Nous choisissons de tout contenir dans une unique partition pour ensuite terminer le partitionnement et appliquer les modifications.  
  
![379350148-faf41587-d4f0-45f8-ad53-627e89235223](https://github.com/user-attachments/assets/5ffb9096-475d-4768-9597-2f7a19fd3395)  
![379350569-1360a444-4846-4fb6-be8b-28f8575bfd9e](https://github.com/user-attachments/assets/11155809-72fb-436f-9b41-86ab1c0b505a)  
  
Il est important de bien formater l'ensemble des partitions.  
  
![379350932-9e14a108-72d5-4f05-9d81-3f05e989e408](https://github.com/user-attachments/assets/3149fd4f-9041-4b10-baf8-4870433ba446)  
  
Pour soucis de légèreté, nous avons choisi de refuser l'analyse des supports d'installation.  
  
![379374965-f0d4b551-7b26-424e-81ce-be3beb89368f](https://github.com/user-attachments/assets/57ccf5c7-be0d-4ae4-9b07-58a8195fba3d)  
  
Il nous est encore demandé de nous localiser en Belgique pour la bonne installation des paquets.  
  
![379375605-cdfbb175-6c40-494c-b682-658f0fd2f208](https://github.com/user-attachments/assets/0d9d89d3-16f6-4bb3-8fd8-8bfa219fef03)  
  
Suite à une erreur dans la gestion de l'image miroir (RAID1), nous avons décidé de passer cette heure ('Revenir en arrière') et de continuer sans miroir.  
    
![image](https://github.com/user-attachments/assets/e853957a-322a-4ef2-991d-680bd4204e99)   
![379376401-8238c6da-e083-4c51-9bd2-85c2f5d33a63](https://github.com/user-attachments/assets/38b81386-c549-4453-aef1-8682cbfe73f8)  
  
Puisque nous n'utiliserons pas cette VM comme interface usuelle, nous refusons l'étude statistique.  
  
![image](https://github.com/user-attachments/assets/3dd5b109-43de-49fc-8741-3929346f2e50)  
  
Enfin, nous acceptons le programme de démarrage GRUB et nous l'installons dans un répertoire propre (*/dev/sda*).  
  
![379377533-7e92212a-8a82-4a07-9b52-d3e252d5de63](https://github.com/user-attachments/assets/233c2b64-95b7-44c0-bbdd-2df69d66f961)  
![379378339-6047718b-040c-4a4e-9f91-08e6e25246a9](https://github.com/user-attachments/assets/b03a17c6-0a7f-442b-a31c-a421814161b4)  
  
Nous pouvons maintenant nous connecter aux VMS via l'utilisateur propre créer pour chacun d'eux.  
  
# Activation du routage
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