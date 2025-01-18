# Présentation du laboratoire
Ce laboratoire décrit comment transférer des rôles FSMO (opérations à maître unique flottant), également appelés rôles de maître d’opérations, à l’aide des outils de composant logiciel enfichable Active Directory dans MMC (Microsoft Management Console).

# Les Rôles FSMO
Dans une forêt, au moins cinq rôles FSMO sont attribués à un ou plusieurs contrôleurs de domaine. Les cinq rôles FSMO sont les suivants :
* **Contrôleur de schéma** : le contrôleur de schéma du domaine contrôle toutes les mises à jour et les modifications apportées au schéma. Pour mettre à jour le schéma d’une forêt, vous devez avoir accès au contrôleur de schéma. Il ne peut y avoir qu’un seul contrôleur de schéma dans toute la forêt.
* **Maître d’opérations des noms de domaine** : le maître d’opérations des noms de domaine contrôle l’ajout ou la suppression de domaines dans la forêt. Il ne peut y avoir qu’un seul maître d’opérations des noms de domaine dans toute la forêt.
* **Maître d’infrastructure** : l’infrastructure est responsable de la mise à jour des références des objets de son domaine vers des objets d’autres domaines. À tout moment, il ne peut y avoir qu’un seul contrôleur de domaine agissant en tant que maître d’infrastructure dans chaque domaine.
* **Maître des ID relatifs (RID)** : le maître RID est responsable du traitement des demandes de pool RID provenant de tous les contrôleurs de domaine d’un domaine particulier. À tout moment, il ne peut y avoir qu’un seul contrôleur de domaine agissant en tant que maître RID dans le domaine.
* **Émulateur PDC** : l’émulateur PDC est un contrôleur de domaine qui se présente comme le contrôleur de domaine principal (PDC) pour les stations de travail, les serveurs membres et les contrôleurs de domaine qui exécutent des versions antérieures de Windows. Par exemple, si le domaine contient des ordinateurs qui n’exécutent pas le logiciel client Microsoft Windows XP Professionnel ou Microsoft Windows 2000, ou s’il contient des contrôleurs de domaine secondaires Microsoft Windows NT, l’émulateur PDC agit comme un PDC Windows NT. Il s’agit également de l’explorateur principal de domaine, qui gère les incohérences de mot de passe. À tout moment, il ne peut y avoir qu’un seul contrôleur de domaine agissant comme émulateur PDC dans chaque domaine de la forêt.  
  
Vous pouvez transférer des rôles FSMO à l’aide de l’utilitaire de ligne de commande Ntdsutil.exe ou à l’aide d’un outil enfichable MMC. Selon le rôle FSMO que vous souhaitez transférer, vous pouvez utiliser l’un des trois outils enfichables MMC suivants :  
* Composant logiciel enfichable MMC Active Directory Schéma  
* Composant logiciel enfichable Domaines et approbations Active Directory  
* Utilisateurs et ordinateurs Active Directory  
  
Si un ordinateur n’existe plus, le rôle doit être saisi. Pour saisir un rôle, employez l’utilitaire Ntdsutil.exe.  
  
Utiliser le composant logiciel enfichable Contrôleur de schéma Active Directory pour transférer le rôle de contrôleur de schéma. Avant de pouvoir utiliser ce composant logiciel enfichable, vous devez inscrire le fichier Schmmgmt.dll.  

# Inscrire Schmmgmt.dll
1. Cliquez sur Démarrer, puis sur Exécuter.
2. Tapez regsvr32 schmmgmt.dll dans la zone Ouvrir, puis cliquez sur OK.
3. Cliquez sur OK lorsque vous recevez le message indiquant que l’opération a réussi.

# Transférer le rôle de contrôleur de schéma
1. Cliquez sur Démarrer, cliquez sur Exécuter, tapez mmc dans la zone de texte Ouvrir, puis cliquez sur OK.
2. Dans le menu Fichier, cliquez sur Ajouter/Supprimer un composant logiciel enfichable.
3. Cliquez sur Ajouter.
4. Cliquez sur Schéma Active Directory, puis sur Ajouter, puis Fermer, puis OK.
5. Dans l’arborescence de la console, cliquez avec le bouton droit sur Schéma Active Directory, puis cliquez sur Modifier le contrôleur de domaine.
6. Cliquez sur Spécifier le nom, tapez le nom du contrôleur de domaine qui sera le nouveau titulaire du rôle, puis cliquez sur OK.
7. Dans l’arborescence de la console, cliquez avec le bouton droit sur Schéma Active Directory, puis cliquez sur Maître d’opérations.
8. Cliquez sur Modifier.
9. Cliquez sur OK pour confirmer que vous souhaitez transférer le rôle, puis cliquez sur Fermer.

# Transférer le rôle de Maître d’opérations des noms de domaine
1. Cliquez sur Démarrer, pointez sur Outils d’administration, puis cliquez sur Domaines et approbations Active Directory.
2. Cliquez avec le bouton droit sur Domaines et approbations Active Directory, puis cliquez sur Se connecter au contrôleur de domaine.
3. Effectuez l’une des actions suivantes :  
 * Dans la zone Entrez le nom d’un autre contrôleur de domaine, tapez le nom du contrôleur de domaine qui sera le nouveau détenteur du rôle, puis cliquez sur OK.  
  
ou  
 * Dans la liste Ou sélectionner un contrôleur de domaine disponible, cliquez sur le contrôleur de domaine qui sera le nouveau détenteur du rôle, puis cliquez sur OK.
4. Dans l’arborescence de la console, cliquez avec le bouton droit sur Domaines et approbations Active Directory, puis cliquez sur Maître d’opérations.
5. Cliquez sur Modifier.
6. Cliquez sur OK pour confirmer que vous souhaitez transférer le rôle, puis cliquez sur Fermer.

# Transférer les rôles Maître RID, Émulateur PDC et Maître d’infrastructure
1. Cliquez sur Démarrer, pointez sur Outils d’administration, puis cliquez sur Utilisateurs et ordinateurs Active Directory.
2. Cliquez avec le bouton droit sur Utilisateurs et ordinateurs Active Directory, puis cliquez sur Se connecter au contrôleur de domaine.
3. Effectuez l’une des actions suivantes :  
 * Dans la zone Entrez le nom d’un autre contrôleur de domaine, tapez le nom du contrôleur de domaine qui sera le nouveau détenteur du rôle, puis cliquez sur OK.  
  
ou 
 * Dans la liste Ou sélectionner un contrôleur de domaine disponible, cliquez sur le contrôleur de domaine qui sera le nouveau détenteur du rôle, puis cliquez sur OK.  
4. Dans l’arborescence de la console, cliquez avec le bouton droit sur Utilisateurs et ordinateurs Active Directory, pointez sur Toutes les tâches, puis cliquez sur Maître d’opérations.
5. Cliquez sur l’onglet correspondant au rôle à transférer (RID, PDC ou Infrastructure), puis cliquez sur Modifier.
6. Cliquez sur OK pour confirmer que vous souhaitez transférer le rôle, puis cliquez sur Fermer.

# Bibliographie
* https://learn.microsoft.com/fr-fr/troubleshoot/windows-server/active-directory/view-transfer-fsmo-roles?utm_source=chatgpt.com