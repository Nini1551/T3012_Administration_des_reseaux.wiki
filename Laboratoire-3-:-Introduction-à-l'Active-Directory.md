Laboratoire réalisé par HUYBRECHTS Louis (Nini1551), NOPPE Hugo (NoppeHugo) et VERBIEST Mateo (Correba)

# Présentation du laboratoire
  
Dans le cadre de ce cours de laboratoire, nous allons devoir configuré un Active Directory. L'Active Directory est une mise en oeuvre Windows afin de fournir un sécurisé sécurisé et facilité d'authentification à un réseau via l'utilisation d'utilisateur propre et de groupe d'utilisateur. Afin de mettre ceci en oeuvre, il sera ici nécessaire de mettre en place deux VMs sous le système d'exploitation Windows. La première machine sera notre Domain Controller. Elle fera office d'Active Directory ainsi que de serveur DHCP, DNS et de partage de fichiers. Il sera ensuite nécessaire de configurer l'Active Directory avant de tester la mise en place des utilisateurs et des groupes d'utilisateur avec la seconde machine qui fera office de machine cliente.  
  
Le laboratoire sera considéré comme réussi lorsque nous pourrons nous connecter à un utilisateur préalablement configuré sur la machine serveur depuis la machine cliente.  
  
# Préambule
  
Nous garderons, dans ce laboratoire, les différents réseaux mis en place. Nous pouvons tout de même effacer les VMs mises préalablement en place. Nous gardons toutefois la VM1, sur le réseau 'lan' que nous plaçons sur le VLAN 231, notre futur VLAN Serveur, afin de facilement tester les connexions avec la future machine serveur.  
  
## Appliquer un VLAN à un pont

Sur la machine distante, il suffit d'éditer le pont pour y appliquer un tag VLAN (VMX > Hardware > le pont que nous voulons éditer > VLAN tag). Pour éviter que plusieurs groupes différents utilisent les mêmes les VLAN, chaque groupe a des VLANs propres. Nous avons à notre disposition les VLAN 23X, qui vont donc de 230 à 239.
  
## Mise en place de Directories
  
Dans le cadre de ce laboratoire, nous utiliserons un système d'exploitation Windows beaucoup plus lourd que de machines Debian utilisées durant les derniers laboratoires. Pour ça, nous troquons l'espace de stockage ZFS préalablement configuré pour des Directories qui permettront un espace de stockage bien plus vaste. Nous devons pour ça effacer les espaces de stockage préalables sur le Proxmox de la machine distante (hyp-stu-232 > Disks > ZFS > *Clic droit sur l'espace de stockage* > Remove > Remove).  
  
![image](https://github.com/user-attachments/assets/f100d516-9930-435a-bb99-22015565bdb1)
![image](https://github.com/user-attachments/assets/d85873cb-5b81-48be-a415-ed31d7f68b99)  
  
Nous créons ensuite deux espace de stockage "Directory", un système de stockage propriétaire de Windows. Le premier stockage est créé sur l'hyperviseur (hyp-stu-232 > Directory > Create : Directory).  
![image](https://github.com/user-attachments/assets/418936d3-c35c-4b81-9cfc-d840bc1d60ae)  
  
Nous stockons ce disque dans le répertoire de stockage de disques '/dev/vdc' sur le système de fichier 'ext4'.Pour le nommer, nous le faisons concorder avec l'hyperviseur avec le nom 'D232' pour 'Directory de l'hyperviseur 232'.  
  
![image](https://github.com/user-attachments/assets/91de06a5-cf53-43fe-9590-fe464a642b4c)  
  
Nous créons ensuite un espace de stockage plus grand réparti sur les deux hyperviseurs (Datacenter > Disks > Add > Directory)  
  
![image](https://github.com/user-attachments/assets/29aa6099-4102-46f3-a39c-4b27da192056)  
  
Cet espace contiendra notre disque ISO, nous le nommons donc ainsi. Il est nécessaire d'activer le contenu 'ISO Image'.  
  
![image](https://github.com/user-attachments/assets/2584ea4f-924e-47a7-90ba-403c8073ee42)  

# Installation de Windows sur un Proxmox
  
## Installation des images ISO
  
Dans l'espace ISO que nous venons de créer, nous allons installer deux images (ISO > ISO Images > Download from URL). [La première image](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US.) est celle d'un système d'exploitation Windows Server 2022 qui accueillera à terme notre Domain Controller que nous téléchargeons via l'URL de l'image. En faisant des recherches sur [Le site de Windows Server](https://www.microsoft.com/fr-be/industry/?rtc=1), nous avons trouvé [une version francophone et localisé pour la France de Windows Server 2022](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x40c&culture=fr-fr&country=FR). Pour plus de facilité, nous utilisons cette dernière pour la suite.  
  
![image](https://github.com/user-attachments/assets/33f8dc6f-8bd1-41e5-becf-d9b74afbca97)  
  
[La seconde image](https://info.microsoft.com/ww-landing-windows-server2022.html) que nous téléchargeons simule des disques supplémentaires pour les systèmes d'exploitation Windows. Sans ça, nos machines ne reconnaitront aucun disque.  
  
![image](https://github.com/user-attachments/assets/42053940-398b-4fe8-bc3f-2b0338171d23)  
  
## Création d'une machine virtuelle Windows
  
Une fois ceci fait, comme vu [précédemment](https://github.com/Nini1551/T3012_Administration_des_reseaux/wiki/Laboratoire-1-:-Installation-et-d%C3%A9couverte-de-l%E2%80%99hyperviseur-Proxmox#installation-des-vms), Nous allons créer deux VMs identiques au départ : une pour notre serveur Domain Controller, nommé 'Win-Serv', et une autre pour notre client, nommé 'Win-Client'. Nous lions les machines au disque D232, sur base de l'image Windows Server 2020 avec notre image disque comme controlleur.  
  
![image](https://github.com/user-attachments/assets/9bc67077-35f9-45f9-9e4e-caa7a03f283c)  
![image](https://github.com/user-attachments/assets/b097d802-50d6-4347-a60e-60de5a7c2acd)  
  
Nous limitons, pour chaque VM, son stockage à 50Gb.  
  
![image](https://github.com/user-attachments/assets/68817205-9187-490c-bc84-f322347fcdce)  
  
Suite à des soucis pour afficher le GUI Windows, nous passons par la carte graphique SPICE. Enfin, nous lions ces machines aux VLANs dédiés du réseau 'lan'. Un VLAN permet la sécurisation d'un réseau et isole plusieurs machine qui sont pourtant cablée ensemble. Notre groupe, le groupe 23, a, dédié, les VLAN 23X (de 230 à 239). Le serveur aura sera sur le VLAN 231 alors que le client sera sur le VLAN 232.  
  
![image](https://github.com/user-attachments/assets/71400053-84c6-4b0e-9670-dad06e351c0d)
  
Nous démarrons ensuite la VM, avec SPICE, et nous dirigeons vers la console de celle-ci. Rapidement, il est nécessaire d'appuyer sur n'importe quelle touche au risque de se retrouver dans la configuration du BIOS. Dans ce cas, nous vous conseillons de redémarrer la VM. Nous pouvons ensuite commencer l'installation GUI de Windows Server 2022 en configurant le langue en Français, sur le fuseau horaire localisé en Belgique et avec un clavier belge.  
  
![image](https://github.com/user-attachments/assets/8fa18d6a-b390-42ce-b2ac-42a168471d6e)  
![image](https://github.com/user-attachments/assets/85691865-a1ca-4ee5-9f9b-8261a6f7859e)  
  
Nous sélectionnons l'installation standard de Windows Server 2022.  
  
![image](https://github.com/user-attachments/assets/5894b85a-463a-4c34-9eb6-066ed35242e8)
  
Nous acceptons les règles de confidentialité et nous choisissons l'installation automatique.  
  
![image](https://github.com/user-attachments/assets/ccc7d69c-03ce-4708-aaa8-e18a7d484eee)
![image](https://github.com/user-attachments/assets/c30516d9-7136-4987-bf71-2dfd20141a24)  
  
Nous choisissons le disque préalablement configuré de 50Gb et installons le pilote RedHat VirtiO 2022 afin de concorder avec notre image lié aux disques.  
  
![image](https://github.com/user-attachments/assets/43d02e12-3010-42b8-82a2-37868ded0680)  
![image](https://github.com/user-attachments/assets/62f0e9c2-ff30-4523-95f7-a2f4a5093ab9)  
  
Enfin, nous paramétrons le mot de passe administrateur de la machine.  
   
![image](https://github.com/user-attachments/assets/573c8be2-c562-4e73-9cb9-269ff71f6088)  
  
Cela fait, il est nécessaire de recommencer la manipulation pour la machine cliente 'Win-Client'.  
  
Il faut maintenant configuré pour la machine serveur une adresse IP statique (Control Panel > Network Connections > Ethernet > Protocole Internet Version 4) et lui donnons l'adresse 10.23.1.100, le '1' étant pour le VLAN SERVEUR 231 et le '100' a été choisi car il est facile à retenir. Le masque du réseau est le 255.255.255.0 et la passerelle est le '10.23.1.1' préalablement configuré dans un laboratoire précédent.  
  
![image](https://github.com/user-attachments/assets/2630eeab-e905-4b08-a234-0f4f993447de)  
  
Nous vérifions la mise à jour de la nouvelle adresse en le vérifiant sur l'interface du serveur local (Server Manager > Local Server) ou via un contact depuis la VM1, sur le même VLAN que la machine 'Win-Serv' (`ping 10.23.1.1` depuis la console).  
  
![image](https://github.com/user-attachments/assets/3e944f56-dac3-403f-8113-38860e6dba2b)  
  
# Configuration du Domain Server

Un **Domain Server** peut se référer à plusieurs concepts selon le contexte, mais il est généralement lié à la gestion des noms de domaine ou à l'administration réseau. Ces concepts sont appelés "rôles FSMO" (pour Flexible Single Master Operation), sont uniques et sont principalement 5 :  
* **Maître d’attribution des noms de domaine** : il est autorisé à distribuer des noms de domaine aux contrôleurs de domaine, lors de la création d’un nouveau domaine.
* **Contrôleur de schéma** : il sera le seul à pouvoir initier des changements au niveau de la structure de l’annuaire
* **Maître RID** : il attribue des blocs de RID (Relative ID) aux contrôleurs de domaine pour s'assurer que les SID (Security ID) des objets soient uniques.
* **Maître d’infrastructure** : il doit gérer les références d’objets au sein du domaine.
* **Émulateur PDC** : il assure diverses missions liées à la sécurité et, par défaut, la fonction de serveur de temps pour l’ensemble du domaine.
  
![cours-active-directory-23](https://github.com/user-attachments/assets/7bce0d95-3c6d-4cc3-93ed-d31e26a30182)
  
Nous allons tout d'abord mettre en place l'Active Directory. Pour ce faire, Nous allons ajouter une fonctionnalité à notre serveur (Server Manager > Dashboard > Manage > Add Roles and Features).  
  
![image](https://github.com/user-attachments/assets/52bfcf78-5416-4a66-a690-4cf22779d1de)  
  
Cette fonctionnalité doit ainsi être mise en place sur la machine serveur l'Active Directory Azure.  
  
![image](https://github.com/user-attachments/assets/b5bd97da-4250-49eb-a402-3ef100907ca0)
![image](https://github.com/user-attachments/assets/029d5a13-56a1-4f19-b8c5-d8834ce35e2c)
![image](https://github.com/user-attachments/assets/90990f25-1db7-4ac7-aa61-41db09ba6ac2)
![image](https://github.com/user-attachments/assets/39430535-ff1a-48c7-8d5f-f4478f9822f8)
![image](https://github.com/user-attachments/assets/e83a5870-cafc-4bf8-9e4d-74831df60718)
![image](https://github.com/user-attachments/assets/3d8e0631-3d1b-4a7d-99d5-d033868d2383)
  
Il nous est ensuite demandé de configurer un serveur DHCP et un serveur DNS, pour le moment posé par défaut, avant de conclure la mise en place de l'Active Directory. Il s'agit en effet de ce qu'on va mettre en place ultérieurement lors de l'installation d'un VPN sur le réseau.  
  
![image](https://github.com/user-attachments/assets/e76c5385-9d4d-4081-ad6b-db007ef5c161)
![image](https://github.com/user-attachments/assets/58d8d78d-bd15-4a70-82ac-80e8537a4ed2)
![image](https://github.com/user-attachments/assets/c0ea3647-bbaf-4082-90b4-1922f26880ea)
 
# Configuration du Domain Controller 
  
## Mise en place des utilisateurs
  
Pour chaque membre du groupe, nous allons créer un utilisateur au sein de l'Active Directory (Server Manager > Tools > Active Directory Users and Computers).  
  
![image](https://github.com/user-attachments/assets/599179dd-b933-43a7-a1bd-9be5b084b896)  
  
Nous y créons trois répertoires d'entité : les utilisateurs, les groupes et les ordinateurs.  
  
![image](https://github.com/user-attachments/assets/1f35c41b-2119-41e2-bbd9-c1248429477d)  
  
Nous créons ensuite, pour chaque membre du groupe, un utilisateur avec son nom, son prénom, son nom complet, son login et ses initiales.  
  
![image](https://github.com/user-attachments/assets/6a4b67c5-3392-4584-bceb-323b308efa80)  
  
Nous créons ensuite un groupe d'étudiants dans lequel sera ajouté chaque utilisateur.  
  
![image](https://github.com/user-attachments/assets/534ef005-1ed9-436d-907d-a49b384f1436)
![image](https://github.com/user-attachments/assets/2dce143e-3d28-4a3b-86a0-b8d1f4020ff8)  
  
# Configuration de la machine cliente
  
Nous devons maintenant configure la machine cliente. Pour ce faire, il suffit de placer la configuration de adresse IP en concordance avec celle du Domain Controller qui, en tant que sue serveur DNS, lui enverra une adresse (Control Panel > Network Connections > Ethernet > Protocole Internet Version 4 > Utiliser l'adresse de serveur DNS suivante > 10.23.1.100).  
  
![image](https://github.com/user-attachments/assets/f77dd26c-edfd-4664-bd0b-30b9ca77cea3)  
  
Nous devons ensuite placer la machine cliente sur le bon domaine DNS, qui est formation23.lab en référence à notre numéro de groupe ainsi que le nom DNS que nous utilisons depuis le BLOC2 'formation.lab' (Server Manager > Local Server > Domain > Change > Domain > 'formation23.lab').  
  
![image](https://github.com/user-attachments/assets/4ed1754d-d039-4cf9-a34d-f7daf00bf1f7)  
  
Une fois nos utilisateurs et notre groupe mis en place, nous allons devoir mettre en place des règles globales. Ces règles sont nommés GPO, pour Group Policy Objects. Pour ceci, il est nécessaire de retourner sur la machine Serveur est de bouger la machine cliente dans la liste de machines 'ordinateurs' depuis la liste des machines (Computers > Win-Client > "Clic droit" > Move > ordinateurs). 
  
![image](https://github.com/user-attachments/assets/75068e54-dc80-40a2-baa1-1929ac421093)
  
## Mise en place des GPO
  
Nous pouvons donc accéder à la gestion des GPOs depuis le Domain Controller (Server Manager > Tools > Group Policy Management).  
  
![image](https://github.com/user-attachments/assets/776f9516-9469-4718-8b66-028ad0aa9ded)  
  
Le Domain Server est ainsi configuré et est opérationnel à l'utilisation.
  
![Screenshot 2024-11-13 002641](https://github.com/user-attachments/assets/b762be5f-0606-4da3-ac6e-747539baf86c)
![Screenshot 2024-11-13 002751](https://github.com/user-attachments/assets/cc9c6e8a-b4dd-4e75-bd86-c4f197d34ff6)
![Screenshot 2024-11-13 002458](https://github.com/user-attachments/assets/01f72ed7-6c61-4b20-b55a-700b2ab3bb6e)
![Screenshot 2024-11-13 002351](https://github.com/user-attachments/assets/e9408274-f61a-4d32-a6e0-b2f668d3219e)
![Screenshot 2024-11-13 003312](https://github.com/user-attachments/assets/77f06724-ebc0-40b9-8030-453cb5d9895d)
![Screenshot 2024-11-13 003422](https://github.com/user-attachments/assets/44546a7d-e519-4ea4-8fea-f17e6196fe69)
![Screenshot 2024-11-13 004108](https://github.com/user-attachments/assets/bb66430a-37e1-4112-bc09-63df17f070e0)
![Screenshot 2024-11-13 004312](https://github.com/user-attachments/assets/08c47106-197d-49f7-b586-0d3db7824333)
![Screenshot 2024-11-13 004558](https://github.com/user-attachments/assets/7eb8ef80-80dc-45da-9d3b-bc168becf35d)

# Bibliographie 
  
* https://fr.wikipedia.org/wiki/Active_Directory
* https://www.it-connect.fr/chapitres/les-cinq-roles-fsmo/