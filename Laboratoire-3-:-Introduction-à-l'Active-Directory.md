# Présentation du laboratoire 

ans le cadre de ce cours de laboratoire, nous allons être introduit, entre autres, à l'utilisation et la mise en place d'un Active Directory. Un Active Directory, propriétaire de Microsoft, est un ensemble de service qui gère et stocke l'ensemble des utilisateurs d'un système.  

#Prérequis pour ce labo
##Préparer l’espace de stockage

Vider l’espace de stockage actuel des disques locaux.
![image](https://github.com/user-attachments/assets/f100d516-9930-435a-bb99-22015565bdb1)

Supprimer l’espace de stockage ZFS existant sur ces disques.
![image](https://github.com/user-attachments/assets/d85873cb-5b81-48be-a415-ed31d7f68b99)

Créer un nouvel espace de stockage de type "Directory" :
![image](https://github.com/user-attachments/assets/29aa6099-4102-46f3-a39c-4b27da192056)

Créer le Directory sur l’hyperviseur.
![image](https://github.com/user-attachments/assets/418936d3-c35c-4b81-9cfc-d840bc1d60ae)
![image](https://github.com/user-attachments/assets/91de06a5-cf53-43fe-9590-fe464a642b4c)

Puis créer un Directory au niveau du Datacenter en activant "ISO image".
![image](https://github.com/user-attachments/assets/5501923d-a9c4-43c1-8788-b689cb82ebc2)
![image](https://github.com/user-attachments/assets/2584ea4f-924e-47a7-90ba-403c8073ee42)


# Installation de Windows sur un Proxmox

Pour passer à une ligne : 'tab'  
Pour Ctrl+Alt+Del :  Fleche de gauche > Extra Keys > Ctrl+Alt+Del  
Pour Carte Réseau : C:virtio....  
  
# Mise en place d'un Active Directory
  
# Mise en place d'un serveur DNS
  
# Bibliographie 
  
# Potentiel Troubleshoot

PROBLEME : Pas de disques  
Disque par défaut Proxmox : VirtIO SCSI Single  
SOLUTION : Ajouter un disque via une image driver Windows  
  
Droit au VLAN 23X (230 à 239)  
  
Subnet : 10.23.0.0/16  
  
Port Groupe : 1123  
Adresse public du labo : 192.190.85.62 (vraiment pas sur sur ...)
  
## Appliquer un VLAN à un pont

Sur la machine distante, il suffit d'éditer le pont pour y appliquer un tag VLAN (VMX > Hardware > le pont que nous voulons éditer > VLAN tag). Pour éviter que plusieurs groupes différents utilisent les mêmes les VLAN, chaque groupe a des VLANs propres. Nous avons à notre disposition les VLAN 23X, qui vont donc de 230 à 239.