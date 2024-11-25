# Rôles FSMO

Dans une forêt Active Directory, il existe au moins cinq rôles FSMO (Flexible Single Master Operation) attribués à un ou plusieurs contrôleurs de domaine. Ces cinq rôles FSMO sont :

Maître de schéma : Le contrôleur de domaine maître de schéma contrôle toutes les mises à jour et modifications du schéma. Pour mettre à jour le schéma d'une forêt, vous devez avoir accès au maître de schéma. Il ne peut y avoir qu'un seul maître de schéma dans toute la forêt.

Maître d'attribution des noms de domaine : Le contrôleur de domaine maître d'attribution des noms contrôle l'ajout ou la suppression de domaines dans la forêt. Il ne peut y avoir qu'un seul maître d'attribution des noms de domaine dans toute la forêt.

Maître d'infrastructure : Le maître d'infrastructure est responsable de la mise à jour des références d'objets de son domaine vers des objets d'autres domaines. À tout moment, un seul contrôleur de domaine peut agir en tant que maître d'infrastructure dans chaque domaine.

Maître RID (Relative ID) : Le maître RID est chargé de traiter les demandes de pools RID provenant de tous les contrôleurs de domaine d'un domaine particulier. À tout moment, un seul contrôleur de domaine peut agir en tant que maître RID dans le domaine.

Émulateur PDC (Primary Domain Controller) : L'émulateur PDC est un contrôleur de domaine qui se présente comme le contrôleur de domaine principal (PDC) aux stations de travail, serveurs membres et contrôleurs de domaine exécutant des versions antérieures de Windows. Par exemple, si le domaine contient des ordinateurs n'exécutant pas Microsoft Windows XP Professionnel ou Windows 2000, ou s'il contient des contrôleurs de domaine de sauvegarde Windows NT, l'émulateur PDC agit comme un PDC Windows NT. Il est également le maître navigateur du domaine et gère les divergences de mots de passe. À tout moment, un seul contrôleur de domaine peut agir en tant qu'émulateur PDC dans chaque domaine de la forêt.

## 1. Scénarios et Observations

### 1.1 Schema Master
#### **Action :**
- Éteindre le Domain Controller détenant le rôle de Schema Master.  
- Tenter d’ajouter un nouvel attribut au schéma via ADSI Edit.  

#### **Questions et réponses :**
- **Que constatez-vous ?**  
  > Il est impossible d’ajouter un nouvel attribut au schéma Active Directory.  

- **Pourquoi les modifications au schéma ne peuvent-elles pas être effectuées ?**  
  > Le rôle de Schema Master est indispensable pour effectuer des modifications dans le schéma Active Directory. Si ce rôle est indisponible, aucun autre Domain Controller ne peut autoriser ou gérer ces modifications.
  

### 1.2 Domain Naming Master
#### **Action :**
- Éteindre le Domain Controller détenant ce rôle.  
- Essayer d’ajouter un nouveau domaine à la forêt avec l’outil *Active Directory Domains and Trusts*.  

#### **Questions et réponses :**
- **Que constatez-vous ?**  
  > La création d’un nouveau domaine échoue.  

- **Pourquoi la création du nouveau domaine échoue-t-elle ?**  
  > Le Domain Naming Master est responsable de vérifier l’unicité des noms des domaines dans une forêt. S’il est éteint, aucune vérification ni ajout de domaine ne peut être effectué.

### 1.3 RID Master
#### **Action :**
- Éteindre le serveur détenant ce rôle.  
- Tenter de créer dix nouveaux utilisateurs dans *Active Directory Users and Computers*.  

#### **Questions et réponses :**
- **Que constatez-vous ?**  
  > Les dix nouveaux utilisateurs ne peuvent pas être créés, ou seulement une partie d’entre eux.  

- **Pourquoi la création des utilisateurs échoue-t-elle ?**  
  > Le RID Master fournit des pools de RID (Relative Identifiers) utilisés pour générer des SID (Security Identifiers) uniques pour chaque objet. Si le pool est épuisé et que le RID Master est indisponible, de nouveaux objets ne peuvent pas être créés.

### 1.4 PDC Emulator
#### **Action :**
- Éteindre le Domain Controller avec ce rôle.  
- Essayer de changer le mot de passe d’un utilisateur et vérifier la propagation.  

#### **Questions et réponses :**
- **Que constatez-vous ?**  
  > Le changement de mot de passe échoue ou met du temps à se propager.  

- **Pourquoi les changements de mot de passe échouent-ils ?**  
  > Le PDC Emulator agit comme l’autorité principale pour les changements de mots de passe et leur synchronisation. Sans lui, ces changements ne peuvent pas être correctement propagés à travers les contrôleurs de domaine, en particulier dans les environnements multi-sites.

### 1.5 Infrastructure Master
#### **Action :**
- Éteindre le serveur détenant ce rôle.  
- Déplacer un objet entre deux domaines de la forêt et vérifier les références via ADSI Edit.  

#### **Questions et réponses :**
- **Que constatez-vous ?**  
  > Les références aux objets déplacés ne sont pas correctement mises à jour.  

- **Pourquoi les références aux objets déplacés ne sont-elles pas mises à jour ?**  
  > L'Infrastructure Master met à jour les références des objets dans les autres domaines de la forêt. Si ce rôle est indisponible, ces mises à jour ne peuvent pas être effectuées.

# Failover
## 2. Procédure de Basculement des Rôles FSMO

### **Stratégies pour minimiser les impacts des pannes FSMO**

1. **Redondance des contrôleurs de domaine :**  
   Déployer plusieurs Domain Controllers pour assurer la continuité des services AD.

2. **Surveillance proactive :**  
   Utiliser des outils de monitoring pour détecter rapidement les défaillances.

3. **Procédures de transfert rapide :**  
   Former les équipes à transférer les rôles FSMO avec PowerShell ou NTDSUtil.

4. **Sauvegardes régulières :**  
   Planifier des sauvegardes complètes de l’AD, incluant la base NTDS.

5. **Répartition des rôles FSMO :**  
   Héberger les rôles sur plusieurs serveurs pour limiter l’impact des pannes.

6. **Plan de continuité d’activité (PCA) :**  
   Documenter et tester les scénarios de basculement.

7. **Sites Active Directory :**  
   Configurer des sites pour limiter les impacts géographiques.

Ces mesures assurent une gestion efficace des pannes et une meilleure résilience de l’infrastructure.











