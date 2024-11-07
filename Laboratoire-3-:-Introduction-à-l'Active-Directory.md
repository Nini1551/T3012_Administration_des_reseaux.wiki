# Présentation du laboratoire 

ans le cadre de ce cours de laboratoire, nous allons être introduit, entre autres, à l'utilisation et la mise en place d'un Active Directory. Un Active Directory, propriétaire de Microsoft, est un ensemble de service qui gère et stocke l'ensemble des utilisateurs d'un système.  
  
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