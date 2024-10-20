Laboratoire réalisé par HUYBRECHTS Louis, NOPPE Hugo et VERBIEST Mateo
  
# Présentation du laboratoire
Dans le cadre de ce cours de laboratoire, vous allez découvrir, entre autres, le produit « Proxmox Virtual Environment ». Il s'agit d'un hyperviseur, également appelé solution de virtualisation "bare metal". Un hyperviseur de type 1, ou "bare metal", est un logiciel qui s'exécute directement sur le matériel physique d'un serveur, sans système d'exploitation intermédiaire, pour gérer et créer des machines virtuelles.  
  
Pour faire ceci, nous devrons tout d'abord installer une VM Proxmox afin de réaliser le laboratoire. Ensuite, nous devrons paramétrer, via une machine distante, un accès VPN afin de pouvoir nous connecter hors du réseau EPHEC, comme par exemple chez nous. Enfin, nous paramétrons 3 VMs : une VM connectée à un réseau 1 (VM1) ; une VM connectée à un réseau 2 (VM2) ; une VM qui fait routeur entre les deux réseaux 1 et 2 et qui est elle-même connectée à Internet. Le but final du laboratoire demeure que les VM 1 et 2 puissent communiquer entre elles et avec Internet.

# Installation de Proxmox
Il faut tout d'abord se connecter sur le bureau des hyperviseurs Proxmox via le lien suivant : https://hyp-02.lssystem.be (Nous avons choisi l'hyperviseur 02 car nous sommes le groupe 23. Une telle technique permet de ne pas embouteiller un seul hyperviseur). Notre nom d'utilisateur est **stu23** et le mot de passe par défaut est **Test1234**. Une fois connecté, il est possible, et vivement conseillé, de changer le mot de passe, ce qui a été fait immédiatement.  
  
Nous accédons ensuite à la console d'une VM (4231) en l'allumant (clic droit > Start) et en se dirigeant vers l'onglet "Console". Nous y choisissons l'installation via GUI afin d'être aider le plus possible. Puisque nous allons passer par des VMs Debian peu demandante en ressources, nous allouons à cette VM un disque de 8Go. Comme IP, nous lui fournissons l'adresse privée de classe B 172.16.0.23/24. Pour plus de facilité à la distribution des adresses IP, il est intéressant de donner au 8 derniers bits de l'adresse IP la valeur du numéro du groupe. La passerelle globale des groupes est ainsi le 172.16.0.1 (Nous ignorons comment s'est organisé le groupe 1). Notre résolveur DNS est le résolveur public 1.1.1.1 géré par CloudFlare qui offre une solution rapide et privée pour la navigation sur Internet sans revendre les données des utilisateurs à des annonceurs. Le FQDN choisit est le hyp-stu-GID232.ephec.lab. Le numéro 232 a été choisit car il concatène le numéro de groupe 23 et l'hyperviseur 2 utilisé. Le message annonçant un espace de stockage faible peut être ignoré : nous n'allons pas demander de larges ressources, uniquement des VMs Debian. 
  
L'installation faite, nous pouvons ensuite nous connecter, via machine distante, à notre VM.

# Mise en place d'un VPN sur une VM distante
