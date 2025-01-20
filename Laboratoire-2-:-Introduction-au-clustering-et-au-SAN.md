Laboratoire réalisé par HUYBRECHTS Louis (Nini1551), NOPPE Hugo (NoppeHugo) et VERBIEST Mateo (Correba)

# Présentation du laboratoire
  
Dans le cadre de ce cours de laboratoire, nous allons être introduit, entre autres, au clustering et à la gestion de SAN. Le clustering au niveau serveur désigne la séparation des machines d'une même entité en plusieurs groupements. Ainsi, chaque groupement pourra être géré séparément et aura ses autorisations et accès propres. Pour ce faire, nous allons devoir mettre en place un nouvel hyperviseur Proxmox. Afin de prouver le bon fonctionnement de ce nouvel hyperviseur, nous allons ensuite migrer une VM du labo précédent (la VM1) sur cet hyperviseur pour ensuite configurer un réseau local entre les deux hyperviseurs afin de pouvoir accéder, au besoin, aux différents hyperviseurs depuis chacun d'eux. Un réseau de stockage SAN, ou Storage Area Network, est un réseau propre permettant de mutualiser les ressources. Le nouvel hyperviseur créé, nous allons en configurer un entre les deux hyperviseurs afin d'économiser et d'optimiser la gestion de ressources.  
  
Le laboratoire sera considéré comme réussi quand deux VMs sur des hyperviseurs différents pourront communiquer entre elles.  
  
<img src="https://github.com/user-attachments/assets/dfec0ceb-8123-4878-aaf7-297a7d0c19e9" width="100%"/>  
  
![image](https://github.com/user-attachments/assets/62c0d6a9-e1c5-4e51-a480-641fcb91d5c9)

  
# Préambule 

Afin de bien démarrer le laboratoire, il faut préalablement configurer les hyperviseurs Proxmox, l'ancien et le futur nouveau. Nous observons toutefois quelque changements sur le premier hyperviseur.  
* L'interface attaché au bridge LAN (net0) est maintenant attaché au bridge MGMT. Ce bridge permet, en plus de l'accès au jump et donc à Internet, d'avoir une interface physique dédié au management de l'hyperviseur Proxmox, ce qui augmente la sécurité mais aussi la facilité d'utilisation.  
* Pour ne pas perdre accès au bridge LAN, une nouvelle interface attachée à celui-ci est apparu (net3).
* Une interface a maintenant un MTU configuré à 9000 (net2). Celle-ci sera dédiée à la configuration du SAN. Un réseau SAN nécessite un MTU, pour Maximum Transmission Unit ce qui représente la valeur maximale en octet pouvant passer au même moment sur le réseau, de 9000 octets car c'est la taille maximale des trames géante, ou [Jumbo frames](https://fr.wikipedia.org/wiki/Trame_g%C3%A9ante). Ces trames géantes sont des trames Ethernet plus grandes en taille que leur collègues. Ainsi elles demandent moins d'interruptions, puisqu'un seul calcul de routage par routeur passé pour une plus grande quantité de données, et une quantité de données superflues inférieures. Sans un MTU si haut, le partage de fichier d'un noeud à un autre serait bien plus lent et moins efficace. Il en est d'autant plus pour une migration de VM, ce que nous allons faire ici.  
  
Une fois que ceci est vérifié, nous allons mettre en place le nouveau noeud Proxmox, le hyp-stu-232 (4232). Pour ce faire nous allons répéter [le procédé expliqué lors du laboratoire précédent](https://github.com/Nini1551/T3012_Administration_des_reseaux/wiki/Laboratoire-1-:-Installation-et-d%C3%A9couverte-de-l%E2%80%99hyperviseur-Proxmox#installation-de-proxmox). Le seul changement ici est que nous rajoutons au dernier octet de l'adresse IP du noeud 200 de valeur à celle du premier noeud. L'adresse IP de ce second noeud sera donc 172.16.0.223.  
  
![379961641-b7e5f122-b403-4c4f-8c98-7ae96c0b7864](https://github.com/user-attachments/assets/7650554f-5cd1-4104-a409-3888b23f7cc2)   
  
## Désactivation de la contrainte de répertoire de Proxmox

Enfin, afin de désactiver l'obligation d'utiliser les répertoires payants de Proxmox, il est nécessaire de configurer la machine en console. Nous supprimons d'abord le contenu de "/etc/apt/sources.list.d/*" (`rm -r /etc/apt/sources.list.d/*`) pour le remplacer par le contenu du ci-dessous :   /etc/apt/sources.list (`nano /etc/apt/sources.list`) :  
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
  
# Mise en place des différents réseaux

Sur chacun des hyperviseurs sur la machine distante (pour se connecter à la machine distante, nous vous invitons à reconsulter [le procédé établi au laboratoire 1](https://github.com/Nini1551/T3012_Administration_des_reseaux/wiki/Laboratoire-1-:-Installation-et-d%C3%A9couverte-de-l%E2%80%99hyperviseur-Proxmox#mise-en-place-de-lhyperviseur-interne-et-pr%C3%A9paration-%C3%A0-laccueil-des-vms)), nous allons créer 3 nouveaux ponts (System > Network > Create > Linux Bridge). Chacun de ces ponts auront leur utilité propre au sein de la communication entre les deux hyperviseurs.  
  
![382007223-187a0012-a7c1-4cf0-95de-e2c326e8c56b](https://github.com/user-attachments/assets/38bf3cea-38ac-4580-83a4-4d9bdb68d21e)  
  
Lorsque nous allons devoir établir une adresse IP sur un bridge nous déciderons de rajouter pour le second noeud, par facilité, 200 à la valeur du dernier octet de l'adresse IP du premier noeud. Ainsi, l'adresse IP du premier noeud 10.250.0.23 du premier noeud deviendra 10.250.0.223 pour le second. Chaque interface réseau ayant un nom différent entre l'hyperviseur et les VMS, nous avons mis en place un tableau récapitulatif : 

| Nom du réseau | Adresse MAC       | Pont Hyperviseur | Pont VM |
| :------------ |:------------------| :----------------| :-------|
| mgmt (vmbr0)  | BC:24:11:75:62:16 | net0             | enp6s18 |
| mig           | BC:24:11:9D:8F:58 | net1             | enp6s19 |
| san           | BC:24:11:39:2E:51 | net2             | enp6s20 |
| lan           | BC:24:11:17:71:D7 | net3             | enp6s21 |
  
Comme dit plus tôt, le réseau de management du Proxmox existe déjà et a déjà été configuré. Au niveau des VMs, il s'appelle vmbr0 et sert, entre autres, à établir une connexion à Internet.  
  
Le réseau de migration, appelé 'mig', est le pont qui va nous permettre de générer le cluster entre les deux noeuds et d'ainsi créer la migration du premier noeud vers le second. Il faut établir son interface correspondante à celle de la machine haute (enp6s19) et une adresse IP. L'adresse établi est le 10.250.23.23 pour le premier noeud et 10.250.23.223 pour le second avec un masque de 24 bits. La règle ici établie est d'utiliser pour les 2 derniers octets de l'adresse le numéro de notre groupe (23).  
  
<img src="https://github.com/user-attachments/assets/6e7a500d-a066-4421-9de6-3ad580a6ca95" width="49.5%" height="300px"/>
<img src="https://github.com/user-attachments/assets/b2992c97-88f3-44ea-90a7-72c50133e561" width="49.5%" height="300px"/>
  
Le réseau de stockage SAN, appelé 'san', est, comme son nom l'indique, le pont qui va lier les deux noeuds à l'espace de stockage. Afin de correctement le lier à l'interface correspondante de la machine haute (enp6s20), il est nécessaire d'augmenter le MTU, par défaut à 1500 octets à 9000 octets (Advanced > MTU). L'adresse établi est le 10.250.2.23 pour le premier noeud et 10.250.2.223 pour le second avec un masque de 24 bits. La règle ici établie est d'utiliser pour les 2 derniers octets de l'adresse, respectivement le numéro d'hyperviseur utilisé (2) et le numéro de notre groupe (23).  
  
<img src="https://github.com/user-attachments/assets/b964388f-baaf-4a77-9263-2c85c3be2b54" width="49.5%" height="300px"/>
<img src="https://github.com/user-attachments/assets/90672b88-0138-4460-aa1e-0f135b2fed49" width="49.5%" height="300px"/>
  
Le réseau local, appelé 'lan', sera utilisé par les deux VMs pour communiquer entre elles malgré qu'elles soient dans deux hyperviseurs différents. Pour cette raison, il n'est pas nécessaire d'appliquer une adresse IP mais il faut autoriser l'utilisation de VLAN (VLAN aware). Il suffit ensuite de lier le pont à l'interface correspondante de la machine haute (enp6s21).  
  
![382011260-c80395ee-024a-4e05-b0fd-c0951ff18e66](https://github.com/user-attachments/assets/905e9fff-dbf8-4624-a253-593c8147ec52)  
  
Une fois les ponts configurés, il suffit d'appliquer les changements sur chacun des noeuds (Apply Configuration). Les hyperviseurs sont maintenant prêts à la clusterisation.  
  
# Mise en place d'un cluster
  
Pour la création du cluster, il est nécessaire, sur la machine distante, de se connecter au premier hyperviseur (127.16.0.23). Il faut ensuite générer un cluster (Datacenter > Cluster > Create Cluster).  
  
![382017241-316fade4-31d3-4325-acc6-670822bd2968](https://github.com/user-attachments/assets/2f2f5e15-3ba4-41ce-9c1e-d221a86cc750)    
  
Comme identifiant du cluster nous lui donnons le numéro de notre groupe (cluster-23). Il faut ensuite appliquer à ce cluster le pont de migration 'mig'.  
  
Une fois le cluster créé, Il faut maintenant stocker la clé du cluster (Join Information > Join Information).  
  
![382019055-3c1c9673-3af8-4c8f-a265-f5dc139a4899](https://github.com/user-attachments/assets/e22e7e53-64ca-42c1-b831-28293862eaa0)  
![382019177-839eb06c-7316-461d-8149-f88900470778](https://github.com/user-attachments/assets/debaeef7-fb24-4309-9fc3-1cbc1773d3a0)  
  
Nous nous connectons ensuite au second noeud (127.16.0.223) pour que celui-ci rejoigne le cluster en y déposant la clé (Datacenter > Cluster > Join Cluster).  
 
![382019325-0752af53-c24a-48c6-a86b-1ecb7bb6aa93](https://github.com/user-attachments/assets/38fe398d-7ed8-482a-b222-f3194421c0f0)   
![image](https://github.com/user-attachments/assets/2e4b013d-91b6-45f1-a0b5-06720faca6e3)
 
  
Il faut ensuite y configurer le cluster pour y associer le pont de migration 'mig' (10.250.23.23/24) (Datacenter > Options > Migration settings > Network).  
  
![image](https://github.com/user-attachments/assets/f790fd34-2a2b-4f64-a8c2-f8a9833642e7)  
  
Une fois le cluster mis en place, chaque hyperviseur a maintenant accès, via son interface, à l'autre hyperviseur.  
  
# Configuration du SAN
  
Il est maintenant nécessaire de créer un espace de stockage SAN. Pour ce faire, nous allons passer par un [espace iSCSI (Internet Small Computer System Interface)](https://www.lemagit.fr/definition/iSCSI#:~:text=L'appellation%20iSCSI%20(Internet%20Small,sur%20un%20r%C3%A9seau%20TCP%2FIP.) qui nous servira de base pour initialiser notre SAN (Datacenter > Storage > Add > iSCSI)  
  
![382032624-7f6a5c0a-290d-443f-a566-adf71c5a4044](https://github.com/user-attachments/assets/9af7fedb-35bb-45fc-8776-f45083435714)  
  
Il faut maintenant configurer l'espace iSCSI. Son portail est la passerelle par défaut 10.250.2.1, le 2 représentant le numéro de l'hyperviseur que nous utilisons. L'espace doit permettre tous les types de noeuds (Nodes > All) et la cible doit correspondre à celle du numéro de groupe (23).  
  
![382035340-9b9f7d0c-1f64-4d26-b155-e4fd3f47554f](https://github.com/user-attachments/assets/72922ef6-689f-4faf-9ed0-e12db309bc0e)  
  
L'espace iSCI configuré, il faut maintenant mettre en place le SAN tel quel sous forme d'un espace LVM. LVM est un outil de gestion de partition sous Linux offrant plus de flexibilité que les outils traditionnels. Il permet de configurer un espace de stockage utilisable par Proxmox pour stocker les disques virtuels. Il est réputé plus simple d’utilisation et plus léger que ZFS, un autre outil de gestion, il offre cependant moins de fonctionnalités avancées puisqu’il n’offre nativement que la gestion des snapshots (Datacenter > Storage > Add > LVM).  
  
![382035892-9098c71c-7d01-48f3-9e0e-82a25aec3af4](https://github.com/user-attachments/assets/90fdb442-40fe-4e35-8049-66ba9df6608d)    
  
Il faut maintenant configurer l'espace LVM. L'espace de stockage de base est l'espace iSCSI précédemment configuré. Le volume de base est le volume correspondant à celui du numéro de notre groupe (23). De plus, l'espace doit pouvoir être partagé (Shared) et ouvert à tous les noeuds (Nodes > All).  
  
![382037470-a36b0e80-ad00-4301-9551-88fb705e5d64](https://github.com/user-attachments/assets/d05b69ac-d547-4cb2-9137-9ac1c31ffb6c)  
  
Le cluster mis en place et l'espace SAN configuré, il ne reste plus qu'à valider le laboratoire en migrant une VM dans le second hyperviseur.  
  
# Migration d'une VM

Nous avons décidé que les 2 VMs qui vont communiquer sont les VM1 et VM0 du [laboratoire précédent](https://github.com/Nini1551/T3012_Administration_des_reseaux/wiki/Laboratoire-1-:-Installation-et-d%C3%A9couverte-de-l%E2%80%99hyperviseur-Proxmox). Pour rappel, dans le labo précédent nous avions configuré une VM connecté au réseau de management vmbr0, et donc à Internet. Nous l'avions liée ensuite, via deux ponts créés pour l'occasion (vmbr1 et vmbr2), à 2 VMS (VM1 et VM2) qui avaient de par ce fait la capacité de communiquer entre eux et avec Internet. Nous allons donc ici réutiliser la communication entre VM1 et VM0 en remplaçant, tout d'abord, sur chacune d'elles le pont vmbr1 par notre pont local clusterisé 'lan' (VM1 (100) > Hardware > Network device (net0) > Bridge > 'lan').  
  
![Screenshot 2024-11-04 090629](https://github.com/user-attachments/assets/d422a915-ad6f-41f8-9cae-386353711a32)  
![image](https://github.com/user-attachments/assets/f1c40b8b-a59b-4e4d-8996-ed6725677589)

  
Nous pouvons maintenant migrer VM1 vers notre second hyperviseur (4232). Une VM ne pouvant migrer si elle est directement lié à une image local, il faut retirer le lien que VM1 a avec l'image local de boot du système d'exploitation. Celui-ci n'est de toute façon plus nécessaire puisque [le système d'exploitation a déjà été configuré sur VM1](https://github.com/Nini1551/T3012_Administration_des_reseaux/wiki/Laboratoire-1-:-Installation-et-d%C3%A9couverte-de-l%E2%80%99hyperviseur-Proxmox#installation-dun-os-debian-12).  
  
![image](https://github.com/user-attachments/assets/fa50e723-07b3-43b4-8055-1ef7fd04cbff)   
  
Il suffit enfin de sélectionner comme espace l'espace SAN LVM préalablement configuré (clic droit sur VM1 > Migrer).  

![image](https://github.com/user-attachments/assets/1dae5d39-d506-4a0c-96e8-f5b2d08e129b)  
  
Une fois VM1 migrée, il ne reste plus qu'à valider le laboratoire en faisant communiquer VM1 avec VM0 (`ping 127.16.1.123`) et Internet (`ping 1.1.1.1`). Si cette vérification se concrétise, le laboratoire est terminé.  
  
# Bibliographie
* https://fr.wikipedia.org/wiki/Trame_g%C3%A9ante
* https://www.lemagit.fr/definition/iSCSI#:~:text=L'appellation%20iSCSI%20(Internet%20Small,sur%20un%20r%C3%A9seau%20TCP%2FIP.