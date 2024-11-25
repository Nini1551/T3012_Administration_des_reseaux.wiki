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

#### **Questions :**
- **Que constatez-vous ?**  Il est impossible d’ajouter un nouvel attribut au schéma Active Directory.  
- **Pourquoi les modifications au schéma ne peuvent-elles pas être effectuées ?**  
  > **Explication :** Le rôle de Schema Master est le seul qui permet des modifications au schéma AD. Si ce rôle est indisponible, aucun autre contrôleur de domaine ne peut effectuer ces changements.  





