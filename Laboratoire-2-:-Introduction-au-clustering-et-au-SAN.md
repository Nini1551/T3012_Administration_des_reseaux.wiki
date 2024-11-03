Laboratoire réalisé par HUYBRECHTS Louis (Nini1551), NOPPE Hugo (NoppeHugo) et VERBIEST Mateo (Correba)

# Présentation du laboratoire
  
Dans le cadre de ce cours de laboratoire, nous allons être introduit, entre autres, au clustering et à la gestion de SAN. Le clustering au niveau serveur désigne la séparation des machines d'une même entité en plusieurs groupements. Ainsi, chaque groupement pourra être géré séparément et aura ses autorisations et accès propres. Pour ce faire, nous allons devoir mettre en place un nouvel hyperviseur Proxmox. Afin de prouver le bon fonctionnement de ce nouvel hyperviseur, nous allons ensuite migrer une VM du labo précédent (la VM1) sur cet hyperviseur pour ensuite configurer un réseau local entre les deux hyperviseurs afin de pouvoir accéder, au besoin, aux différents hyperviseurs depuis chacun d'eux. Un réseau de stockage SAN, ou Storage Area Network, est un réseau propre permettant de mutualiser les ressources. Le nouvel hyperviseur créé, nous allons en configurer un entre les deux hyperviseurs afin d'économiser et d'optimiser la gestion de ressources.  
  
Le laboratoire sera considéré comme réussi quand deux VMs sur des hyperviseurs différents pourront communiquer entre elles.  
  
![image](https://github.com/user-attachments/assets/4973fd6d-69b8-47fb-918c-1337af6d80b4)  
  
# Préambule 

Afin de bien démarrer le laboratoire, il faut préalablement configurer les hyperviseurs Proxmox, l'ancien et le futur nouveau. Nous observons toutefois quelque changements sur le premier hyperviseur.  
* L'interface attaché au bridge LAN (net0) est maintenant attaché au bridge MGMT. Ce bridge permet, en plus de l'accès au jump et donc à Internet, d'avoir une interface physique dédié au management de l'hyperviseur Proxmox, ce qui augmente la sécurité mais aussi la facilité d'utilisation.  
* Pour ne pas perdre accès au bridge LAN, une nouvelle interface attachée à celui-ci est apparu (net3).
* Une interface a maintenant un MTU configuré à 9000 (net2). Celle-ci sera dédiée à la configuration du SAN. Un réseau SAN nécessite un MTU, pour Maximum Transmission Unit ce qui représente la valeur maximale en octet pouvant passer au même moment sur le réseau, de 9000 octets car c'est la taille maximale des trames géante, ou Jumbo frames. Ces trames géantes sont des trames Ethernet plus grandes en taille que leur collègues. Ainsi elles demandent moins d'interruptions, puisqu'un seul calcul de routage par routeur passé pour une plus grande quantité de données, et une quantité de données superflues inférieures. Sans un MTU si haut, le partage de fichier d'un noeud à un autre serait bien plis lent et moins efficace. Il en est d'autant plus pour une migration de VM, ce que nous allons faire ici.  
  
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

Sur chacun des hyperviseurs, nous allons créer 3 nouveaux ponts (System > Network > Create > Linux Bridge). Chacun de ces ponts auront leur utilit propre au sein de la communication entre les deux hyperviseurs.
