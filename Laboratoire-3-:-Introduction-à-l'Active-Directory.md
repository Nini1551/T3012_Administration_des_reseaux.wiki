Laboratoire réalisé par HUYBRECHTS Louis (Nini1551), NOPPE Hugo (NoppeHugo) et VERBIEST Mateo (Correba)

# Présentation du laboratoire
  
Dans le cadre de ce cours de laboratoire, nous allons devoir configuré un Active Directory. L'Active Directory est une mise en oeuvre Windows afin de fournir un sécurisé sécurisé et facilité d'authentification à un réseau via l'utilisation d'utilisateur propre et de groupe d'utilisateur. Afin de mettre ceci en oeuvre, il sera ici nécessaire de mettre en place deux VMs sous le système d'exploitation Windows. La première machine sera notre Domain Controller. Elle fera office d'Active Directory ainsi que de serveur DHCP, DNS et de partage de fichiers. Il sera ensuite nécessaire de configurer l'Active Directory avant de tester la mise en place des utilisateurs et des groupes d'utilisateur avec la seconde machine qui fera office de machine cliente.  
  
Le laboratoire sera considéré comme réussi lorsque nous pourrons nous connecter à un utilisateur préalablement configuré sur la machine serveur depuis la machine cliente.  
  
# Préambule
  
## Mise en place de Directories
  
Dans le cadre de ce laboratoire, nous utiliserons un système d'exploitation Windows beaucoup plus lourd que de machines Debian utilisées durant les derniers laboratoires. Pour ça, nous troquons l'espace de stockage ZFS préalablement configuré pour des Directories qui permettront un espace de stockage bien plus vaste. Nous devons pour ça effacer les espaces de stockage préalables sur le Proxmox de la machine distante (hyp-stu-232 > Disks > ZFS > *Clic droit sur l'espace de stockage* > Remove > Remove).  
  
![image](https://github.com/user-attachments/assets/f100d516-9930-435a-bb99-22015565bdb1)
![image](https://github.com/user-attachments/assets/d85873cb-5b81-48be-a415-ed31d7f68b99)  
  
Nous créons ensuite deux espace de stockage "Directory", un système de stockage propriétaire de Windows. Le premier stockage est créé sur l'hyperviseur (hyp-stu-232 > Directory > Create : Directory).  
![image](https://github.com/user-attachments/assets/418936d3-c35c-4b81-9cfc-d840bc1d60ae)  
  
Nous stockons ce disque dans le répertoire de stockage de disques '/dev/vdc' sur le système de fichier 'ext4'.Pour le nommer, nous le faisons concorder avec l'hyperviseur avec le nom 'D232' pour 'Directory de l'hyperviseur 232'.  
  
![image](https://github.com/user-attachments/assets/91de06a5-cf53-43fe-9590-fe464a642b4c)  
  
Nous créons ensuite un espace de stockage réparti sur les deux hyperviseurs (Datacenter > Disks > Add > Directory)  
  
![image](https://github.com/user-attachments/assets/29aa6099-4102-46f3-a39c-4b27da192056)  
  
C'est espace contiendra notre disque ISO, nous le nommons donc ainsi. Il est nécessaire d'activer le contenu 'ISO Image'.  
  
![image](https://github.com/user-attachments/assets/2584ea4f-924e-47a7-90ba-403c8073ee42)  

# Installation de Windows sur un Proxmox
  
## Installation des images ISO
  
Pour passer à une ligne : 'tab'  
Pour Ctrl+Alt+Del :  Fleche de gauche > Extra Keys > Ctrl+Alt+Del  
Pour Carte Réseau : C:virtio....  
  
# Mise en place d'un Active Directory
  
# Mise en place d'un serveur DNS
  
# Bibliographie 
  
* https://fr.wikipedia.org/wiki/Active_Directory
  
# Potentiel Troubleshoot

PROBLEME : Pas de disques  
Disque par défaut Proxmox : VirtIO SCSI Single  
SOLUTION : Ajouter un disque via une image driver Windows  
  
Droit au VLAN 23X (230 à 239)  
  
Subnet : 10.23.0.0/16  
  
Port Groupe : 1123  
Adresse public du labo : 193.190.65.82 (vraiment pas sur sur ...)
  
## Appliquer un VLAN à un pont

Sur la machine distante, il suffit d'éditer le pont pour y appliquer un tag VLAN (VMX > Hardware > le pont que nous voulons éditer > VLAN tag). Pour éviter que plusieurs groupes différents utilisent les mêmes les VLAN, chaque groupe a des VLANs propres. Nous avons à notre disposition les VLAN 23X, qui vont donc de 230 à 239.