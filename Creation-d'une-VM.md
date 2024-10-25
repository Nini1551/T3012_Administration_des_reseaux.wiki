# Installation et Configuration de Machines Virtuelles sous Proxmox

Ce guide vous accompagne dans l'installation et la configuration de machines virtuelles (VM) dans le cadre de votre cours d'administration réseau. L’objectif est de simuler des environnements d'exploitation en isolant plusieurs systèmes pour pouvoir tester, configurer et gérer différentes applications réseau de manière sécurisée et efficace.

## Utilisation de Proxmox

Nous utilisons *Proxmox* en tant qu’hyperviseur pour créer, gérer et déployer nos machines virtuelles. Ce laboratoire permet de mettre en pratique des tâches fondamentales d’administration système telles que :

- *L’installation du système d’exploitation* sur une VM,
- *La configuration du réseau* avec des adresses IP adaptées,
- *Le partitionnement des disques*,
- *L’installation d’APT et de GRUB* pour gérer les mises à jour et le démarrage du système.

Les paramètres réseau et système sont ajustés pour refléter les environnements typiques des infrastructures de réseaux locaux.

1. Create VM -> General -> Donnez un ID et un nom a la machine

![image](https://github.com/user-attachments/assets/b35002f8-bbcc-4401-9821-354480c80538)

2. OS -> ISO image -> Selectionner l'ISO debian

![image](https://github.com/user-attachments/assets/b8f1d7f9-631e-47b2-aa02-af72d7de3f49)

3. Disks -> Disk size (GiB) -> Definissez la limite a 4

![image](https://github.com/user-attachments/assets/4755a4ff-fc6f-4ffa-abc9-ad4216e0b43c)

4. Network -> Bridge -> Selectionnez le bridge correspondant a la machine

![image](https://github.com/user-attachments/assets/46f687c1-1665-4e41-a01a-848ce6c2a153)
