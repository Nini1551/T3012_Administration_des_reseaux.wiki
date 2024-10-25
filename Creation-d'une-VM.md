# Création de la VM

Dans cette section, nous abordons la création d'une machine virtuelle (VM) sous Proxmox, qui sera utilisée pour installer un système d'exploitation et configurer des services réseau. La VM sert d'environnement isolé, ce qui facilite les tests sans impact direct sur les machines physiques ou les autres systèmes virtuels.

## Étapes de Création de la VM

1. *Accéder à l’interface de création de VM*  
   Create VM -> *General*  
   - *ID* et *Nom* : Donnez un identifiant unique et un nom à la machine virtuelle.

![image](https://github.com/user-attachments/assets/b35002f8-bbcc-4401-9821-354480c80538)

2. *Configuration du Système d'Exploitation*  
   *OS* -> *ISO image*  
   - Sélectionnez l'ISO de Debian pour l'installation du système d'exploitation.

![image](https://github.com/user-attachments/assets/b8f1d7f9-631e-47b2-aa02-af72d7de3f49)

3. *Définir la Taille du Disque*  
   *Disks* -> *Disk size (GiB)*  
   - Définissez la taille limite du disque sur *4 GiB*.

![image](https://github.com/user-attachments/assets/4755a4ff-fc6f-4ffa-abc9-ad4216e0b43c)

4. *Configurer le Réseau*  
   *Network* -> *Bridge*  
   - Sélectionnez le bridge réseau correspondant à la machine pour établir la connexion au réseau.

![image](https://github.com/user-attachments/assets/46f687c1-1665-4e41-a01a-848ce6c2a153)
