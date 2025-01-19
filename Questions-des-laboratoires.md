# Laboratoire 1 : Installation et découverte de l’hyperviseur Proxmox

# Laboratoire 2 : Clustering et SAN 
## Pourquoi utiliser un MTU de 9000 sur un réseau SAN ?
L’utilisation d’un **MTU (Maximum Transmission Unit)** de 9000, souvent appelé **Jumbo Frame**, sur un réseau SAN (Storage Area Network) vise à améliorer les performances et à optimiser le transfert des grandes quantités de données typiques dans un tel environnement. Voici les raisons principales :

### Réduction du nombre de trames et de la surcharge réseau
* Avec un MTU standard de 1500 octets, une grande quantité de données doit être découpée en de nombreuses petites trames, ce qui augmente la surcharge liée aux headers (Ethernet, IP, TCP/UDP).
* Avec un MTU de 9000 octets, chaque trame transporte plus de données utiles, réduisant :
  * Le nombre total de trames à transmettre.
  * La quantité de métadonnées à inclure dans chaque trame.
  * Le besoin de traitement réseau (moins de vérifications CRC, d’accusés de réception, etc.).

### Amélioration des performances pour les transferts volumineux
* Les réseaux SAN traitent des volumes massifs de données (fichiers, blocs de stockage). En augmentant la taille des trames :
  * Le débit effectif est amélioré, car une plus grande proportion des données transmises est utile.
  * La latence diminue, car le traitement global des trames est plus rapide.

### Réduction de la charge CPU
* Un MTU de 9000 réduit le nombre d'interruptions réseau que le processeur doit gérer.
* Cela libère des ressources CPU sur les serveurs et les hôtes connectés au réseau SAN, permettant à ces ressources de se concentrer sur les applications critiques.

### Optimisation pour les protocoles de stockage sur Ethernet
* Les protocoles courants dans les réseaux SAN basés sur Ethernet, tels que :
  * **iSCSI** (Internet Small Computer Systems Interface).
  * **NFS** (Network File System).
  * **FCoE** (Fibre Channel over Ethernet).
  * Profiteront directement des Jumbo Frames pour transférer de gros blocs de données, ce qui augmente leur efficacité.

### Pertinence dans les environnements virtualisés
* Dans les environnements avec des machines virtuelles et des hyperviseurs (VMware, Hyper-V, etc.), où les E/S entre les hôtes et les systèmes de stockage sont importantes, un MTU de 9000 :
  * Accélère les communications entre les serveurs et le stockage.
  * Améliore les performances globales des charges de travail virtualisées.

### Conditions pour utiliser un MTU de 9000
* **Compatibilité matérielle** : Tous les équipements (switches, routeurs, cartes réseau) doivent être configurés pour supporter un MTU de 9000.
* **Configuration cohérente** : Le MTU doit être identique sur l’ensemble des appareils dans le chemin réseau. Une incompatibilité peut provoquer des erreurs de fragmentation ou des pertes de paquets.
* **Chargement optimal** : Les Jumbo Frames sont particulièrement bénéfiques pour des flux de données volumineux. Pour des flux légers ou interactifs (DNS, HTTP), l’impact est limité.

# Laboratoire 3 : Active Directory
## A quoi correspond l’acronyme “FSMO” dans le cadre de ce cours ? Expliquez brièvement le concept associé ?  
L'acronyme **FSMO** signifie **Flexible Single Master Operations**.  
Dans le cadre des services Active Directory de Microsoft, les rôles FSMO désignent des fonctions spécifiques attribuées à des serveurs au sein d’un domaine ou d’une forêt Active Directory pour garantir le bon fonctionnement et la cohérence des données.  
  
Active Directory repose principalement sur un modèle de réplication multimaster, où plusieurs contrôleurs de domaine peuvent gérer et modifier les données. Cependant, certaines opérations critiques nécessitent une autorité unique pour éviter les conflits. C’est ici qu’interviennent les rôles FSMO, répartis en cinq rôles distincts :  

### Rôles au niveau du domaine :
* **RID Master** : Génère et distribue des pools de RID (Relative Identifiers) aux contrôleurs de domaine pour garantir des identifiants uniques dans le domaine.
* **PDC Emulator** : Simule un contrôleur principal (PDC) pour la rétrocompatibilité avec les anciens systèmes, gère les changements de mot de passe et agit comme serveur de temps.
* **Infrastructure Master** : Gère les mises à jour des références d’objets entre plusieurs domaines (en environnement multidomaines).

### Rôles au niveau de la forêt :
* **Schema Master** : Contrôle les mises à jour du schéma de la forêt, qui définit la structure et les types de données pouvant être stockés dans Active Directory.
* **Domain Naming Master** : Gère les ajouts et suppressions de domaines dans la forêt.

## Qu’est-ce qu’une GPO? A quoi ça sert? 

Une **GPO** (**Group Policy Object**) est un ensemble de règles définies dans un environnement Windows Active Directory pour gérer de manière centralisée la configuration et le comportement des utilisateurs et des ordinateurs au sein d'un domaine.  
  
Les GPO permettent aux administrateurs systèmes de contrôler et de standardiser les paramètres de configuration des postes de travail, serveurs et comptes utilisateurs. Elles servent notamment à :  
* Modifier les paramètres du système d'exploitation.
* Restreindre l'accès à certaines fonctionnalités.
* Définir des politiques de mot de passe.
* Limiter les autorisations des utilisateurs (par exemple, interdire l'exécution de certains logiciels).
* Appliquer des règles de pare-feu ou des restrictions réseau.
* Installer ou désinstaller automatiquement des applications sur les postes utilisateurs.
* Gérer les mises à jour des logiciels.
* Configurer automatiquement des imprimantes réseau, des lecteurs réseau ou des scripts de connexion/déconnexion.

## Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group? Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope? 

### Security Group
* Utilisé pour gérer les permissions et la sécurité dans un environnement Active Directory.
* Permet d'accorder des autorisations à des ressources ou à des services.
* Peut être utilisé comme liste de distribution pour l’envoi d’e-mails, en plus des fonctions de sécurité.

### Distribution Group
* Utilisé uniquement pour envoyer des e-mails à plusieurs utilisateurs via Microsoft Exchange ou un autre système de messagerie.
* Ne peut pas être utilisé pour attribuer des autorisations ou des permissions.

### Scopes possibles d'un Security Group

#### Domain Local : 
* Visible et utilisable uniquement dans le domaine où le groupe est créé.
* Sert principalement à accorder des permissions sur des ressources qui se trouvent dans le même domaine.
* Peut inclure des membres provenant d’autres domaines ou forêts.

#### Global :
* Utilisé pour organiser les utilisateurs ou les groupes qui appartiennent au même domaine.
* Peut être utilisé pour accorder des permissions dans son propre domaine ou dans un autre domaine.
* Ne peut inclure que des membres provenant du domaine où il est créé.

#### Universal : 
* Utilisé pour gérer des ressources et des utilisateurs à travers plusieurs domaines au sein d’une même forêt Active Directory.
* Peut inclure des membres de plusieurs domaines et peut être utilisé pour accorder des permissions sur des ressources situées dans plusieurs domaines.
* Nécessite que le mode de la forêt soit configuré en mode natif (pas en mode mixte).

# Laboratoire 4 : Active Directory - FSMO 

## Quels sont les impacts de la panne de chaque rôle FSMO ?
### RID Master (Relative Identifier Master)
#### Impact en cas de panne
* Les contrôleurs de domaine ne peuvent plus obtenir de nouveaux pools de RIDs nécessaires pour créer des objets (par exemple, utilisateurs, groupes, ordinateurs).
* Les nouveaux objets ne peuvent pas être créés si le pool actuel de RIDs est épuisé.
* Pas d’impact immédiat si le pool de RIDs des autres contrôleurs de domaine est encore suffisant.

#### Criticité
Moyenne à élevée selon la fréquence de création de nouveaux objets dans le domaine.

### PDC Emulator (Primary Domain Controller Emulator)
#### Impact en cas de panne
* Des retards ou des échecs peuvent survenir pour les modifications de mot de passe des utilisateurs, car le PDC Emulator est la référence pour les changements récents.
* Les anciens systèmes (par exemple, Windows NT 4.0) qui dépendent du PDC ne peuvent plus authentifier les utilisateurs.
* Le PDC Emulator agit comme la source principale de temps pour tous les contrôleurs de domaine. Une panne peut perturber la synchronisation horaire, essentielle pour Kerberos.
* Les modifications des GPO ne peuvent plus être appliquées tant que le rôle est indisponible.

#### Criticité
Très élevée, car ce rôle est central pour l’authentification et les GPO.

### Infrastructure Master
#### Impact en cas de panne
* Problème de mise à jour des références d’objets inter-domaines dans un environnement multi-domaines : Si un objet (par exemple, un utilisateur) est déplacé ou modifié dans un autre domaine, les mises à jour ne seront pas répercutées dans les groupes de l’actuel domaine.
* Pas d’impact dans un environnement mono-domaine ou si tous les contrôleurs de domaine sont également catalogues globaux (Global Catalogs).

#### Criticité
Faible dans un environnement mono-domaine ou si tous les contrôleurs sont catalogues globaux. Moyenne à élevée dans un environnement multi-domaines.

### Schema Master
#### Impact en cas de panne
* Les modifications du schéma de l’Active Directory
* Pas d’impact sur les opérations quotidiennes ou les objets existants, car ce rôle est rarement sollicité.

#### Criticité
Faible, sauf lors d’une mise à jour ou d’une extension du schéma

### Domain Naming Master
#### Impact en cas de panne
* Impossible d’ajouter ou de supprimer des domaines ou des partitions d’annuaire dans la forêt.
* Pas d’impact sur les opérations quotidiennes des utilisateurs ou sur l’accès aux ressources existantes.

#### Criticité
Faible, sauf en cas de modification de la structure de la forêt (ajout ou suppression de domaines).

## Quelles stratégies pourriez-vous mettre en place pour minimiser ces impacts dans une organisation ? 
Pour minimiser les impacts d'une panne des rôles FSMO dans une organisation, il est essentiel de mettre en place des stratégies de prévention, de répartition des responsabilités et de réaction rapide en cas de problème. Voici des solutions concrètes :  
  
### Répartition optimisée des rôles FSMO
* Éviter de regrouper tous les rôles FSMO sur un seul contrôleur de domaine : Répartir les rôles critiques (comme le PDC Emulator et le RID Master) sur des serveurs différents pour réduire le risque qu’une panne unique impacte plusieurs rôles.
* Adapter la répartition selon la taille de l’organisation : Dans une petite organisation, il peut être acceptable de regrouper les rôles. Dans une grande organisation multi-domaines, répartir les rôles entre plusieurs contrôleurs de domaine par domaine.

### Déploiement de catalogues globaux (Global Catalogs)
* Tous les contrôleurs de domaine ne doivent pas nécessairement être des catalogues globaux : Cependant, en environnement multi-domaines, rendre au moins un contrôleur de domaine par site un catalogue global minimise l’impact des pannes du rôle Infrastructure Master. Cela garantit que les références inter-domaines restent accessibles.

### Redondance et haute disponibilité
* Disposer de plusieurs contrôleurs de domaine : Maintenir au moins deux contrôleurs de domaine par domaine. En cas de panne, les rôles FSMO peuvent être transférés rapidement vers un autre contrôleur. Les rôles FSMO critiques (comme le PDC Emulator et le RID Master) doivent être assignés à des serveurs disposant d’une excellente fiabilité matérielle et réseau.
* Sauvegardes régulières : Effectuer des sauvegardes régulières de l’Active Directory pour pouvoir restaurer rapidement un contrôleur en cas de panne.
* Surveillance active : Utiliser des outils de supervision comme Microsoft System Center, Nagios, ou Zabbix pour détecter les problèmes avant qu'ils ne deviennent critiques.

### Documentation et formation
* Documenter la répartition des rôles FSMO : Maintenir une liste à jour indiquant quel contrôleur de domaine détient chaque rôle FSMO, afin de simplifier les diagnostics en cas de panne.
* Former les administrateurs : S'assurer que les administrateurs système savent comment : Vérifier quel contrôleur détient un rôle FSMO. Transférer ou saisir les rôles en cas de panne d’un contrôleur de domaine.

### Planification et test des transferts de rôles
* Planifier des tests de transfert de rôles FSMO : Simuler des pannes pour tester la capacité de l’organisation à transférer ou saisir un rôle FSMO. Cela permet d’identifier des problèmes potentiels dans le processus avant qu’une panne réelle ne survienne.
* Préparer un plan de reprise après sinistre (DRP) :
Élaborer un plan détaillé pour réagir rapidement en cas de panne prolongée d’un rôle FSMO.

### Surveillance de la synchronisation horaire
* Étant donné que le rôle PDC Emulator agit comme la source de temps pour l’environnement Active Directory : Configurer une source de temps externe fiable (comme un serveur NTP public). Définir des serveurs de temps secondaires au cas où le PDC Emulator deviendrait indisponible.

### Révision régulière de l’environnement AD
* Auditer les ressources et les besoins : Réviser régulièrement la charge des contrôleurs de domaine et leur utilisation des rôles FSMO pour s’assurer qu’ils sont correctement dimensionnés.
* Surveiller l’épuisement des RIDs : Configurer des alertes pour détecter si un contrôleur de domaine approche de l’épuisement de son pool de RIDs.

### Implémentation de la virtualisation
* Héberger les contrôleurs de domaine sur une infrastructure virtualisée (VMware, Hyper-V, etc.) permet de : Bénéficier de fonctionnalités comme les snapshots ou la migration à chaud. Réduire les interruptions en cas de maintenance matérielle.

# Laboratoire 5 : SNMP
## Quels sont les concepts liés eu protocole SNMP ?
SNMP est un protocole utilisé pour superviser et gérer des équipements réseau (routeurs, switches, serveurs, etc.). Il permet de surveiller l’état des dispositifs, de collecter des informations, et d’envoyer des alertes en cas de problème.

### OID (Object Identifier)
Les OID sont des identifiants uniques qui décrivent des objets spécifiques accessibles via SNMP. Chaque OID correspond à une information ou à un paramètre particulier d’un équipement, comme :
* L’utilisation du CPU.
* La capacité d’une interface réseau.
* Le statut d’un équipement.  
  
Les OID sont structurés hiérarchiquement sous forme d’arbre, où chaque nœud a un identifiant numérique.

### MIB (Management Information Base)
Une MIB est une base de données ou un catalogue qui contient des définitions d’objets SNMP. Chaque objet dans la MIB est associé à un OID. La MIB décrit la structure des OID et fournit des informations sur leurs significations et utilisations. Les équipements réseau sont associés à des MIB spécifiques (par exemple, MIB-II pour des informations standard).

### Authentification et Community
Dans SNMP v1 et v2c, une **community** est utilisée pour authentifier les requêtes entre le gestionnaire SNMP et l’agent SNMP. Une community est une sorte de mot de passe simple envoyé en clair dans le réseau. Deux types principaux de community :  
* **Read-Only (RO)** : Permet de lire les données de l’équipement sans modifications.
* **Read-Write (RW)** : Permet de lire et modifier les paramètres d’un équipement.  
  
Les valeurs par défaut des communities sont souvent `public` (RO) et `private` (RW), mais elles doivent être changées pour des raisons de sécurité.

### Apports de SNMPv3
SNMPv3 a été introduit pour remédier aux lacunes de sécurité des versions précédentes. Il apporte les améliorations suivantes :
* SNMPv3 introduit des modèles de sécurité basés sur des utilisateurs et des groupes.
* Les messages sont signés pour vérifier l’identité de l’émetteur.
* Les messages SNMP peuvent être chiffrés pour éviter leur interception par des attaquants.
* Protocoles utilisés : AES ou DES pour le chiffrement.
* Gestion fine des autorisations grâce aux views, permettant de limiter l’accès à certaines parties de la MIB pour des utilisateurs spécifiques.
* Trois niveaux de sécurité :
  * **noAuthNoPriv** : Pas d’authentification ni de chiffrement (similaire à SNMPv2c).
  * **authNoPriv** : Authentification mais sans chiffrement.
  * **authPriv** : Authentification avec chiffrement, offrant un niveau de sécurité maximal

### SNMP Traps
Un SNMP Trap est une notification envoyée de manière asynchrone par un agent SNMP à un gestionnaire SNMP (manager). Contrairement aux requêtes classiques (où le gestionnaire interroge activement l’agent), les traps permettent à l’équipement de signaler spontanément un événement. Lorsqu’un événement significatif se produit (comme une panne, une surcharge ou une alerte), l’équipement génère un trap contenant des informations associées (OID, valeurs, etc.).  
  
Les traps peuvent être perdus si le réseau est saturé ou si aucun mécanisme de retransmission n’est mis en place. Les traps doivent être correctement configurés et associés à un gestionnaire capable de les traiter.



