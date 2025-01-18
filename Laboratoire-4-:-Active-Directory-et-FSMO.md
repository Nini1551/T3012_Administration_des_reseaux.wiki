# **Rôles FSMO**

Dans une forêt Active Directory, il existe cinq rôles FSMO (Flexible Single Master Operation) attribués à un ou plusieurs contrôleurs de domaine (Domain Controllers). Ces rôles sont essentiels pour le bon fonctionnement de l'infrastructure Active Directory.

---

## **1. Description des Rôles FSMO**

1. **Maître de schéma :**  
   - Contrôle toutes les mises à jour et modifications du schéma Active Directory.  
   - Nécessaire pour toute modification du schéma de la forêt.  
   - **Un seul maître de schéma** dans toute la forêt.

2. **Maître d'attribution des noms de domaine :**  
   - Gère l'ajout ou la suppression de domaines dans la forêt.  
   - Vérifie l’unicité des noms de domaines.  
   - **Un seul maître des noms de domaine** dans toute la forêt.

3. **Maître d'infrastructure :**  
   - Responsable de la mise à jour des références d’objets entre les domaines.  
   - **Un seul maître d'infrastructure** par domaine.

4. **Maître RID (Relative ID) :**  
   - Alloue des pools de RID aux Domain Controllers pour la création d'objets (SID).  
   - **Un seul maître RID** par domaine.

5. **Émulateur PDC (Primary Domain Controller) :**  
   - Fournit la compatibilité avec les anciens systèmes (NT4).  
   - Gère les changements de mots de passe et synchronise l'heure.  
   - **Un seul émulateur PDC** par domaine.

---

## **2. Scénarios et Observations**

### **2.1 Schema Master**
- **Action :** Éteindre le Domain Controller détenant ce rôle et tenter d’ajouter un nouvel attribut au schéma.  
- **Observation :** Impossible d’ajouter un nouvel attribut au schéma.  
- **Explication :** Le maître de schéma est indispensable pour toute modification du schéma.  

---

### **2.2 Domain Naming Master**
- **Action :** Éteindre le Domain Controller détenant ce rôle et essayer d’ajouter un domaine à la forêt.  
- **Observation :** La création d’un nouveau domaine échoue.  
- **Explication :** Ce rôle est responsable de l’unicité des noms de domaines. Sans lui, aucune modification structurelle de la forêt n’est possible.

---

### **2.3 RID Master**
- **Action :** Éteindre le serveur détenant ce rôle et tenter de créer plusieurs utilisateurs.  
- **Observation :** La création d’utilisateurs échoue partiellement ou totalement.  
- **Explication :** Le maître RID fournit les identifiants nécessaires pour générer des SID uniques. Sans lui, la création d’objets est bloquée si le pool RID est épuisé.

---

### **2.4 PDC Emulator**
- **Action :** Éteindre ce serveur et essayer de changer un mot de passe.  
- **Observation :** Le changement de mot de passe échoue ou met du temps à se propager.  
- **Explication :** Le PDC Emulator gère les changements de mots de passe et leur synchronisation avec les autres contrôleurs de domaine.

---

### **2.5 Infrastructure Master**
- **Action :** Éteindre ce serveur et déplacer un objet entre deux domaines.  
- **Observation :** Les références des objets déplacés ne sont pas mises à jour.  
- **Explication :** Le maître d'infrastructure est responsable de la mise à jour des références inter-domaines. 

---

## **3. Impacts de la Panne de chaque Rôle FSMO**

1. **Schema Master :**  
   - **Impact :** Impossible de modifier le schéma Active Directory.  
   - **Criticité :** Faible (rarement utilisé en production).  

2. **Domain Naming Master :**  
   - **Impact :** Impossible d’ajouter ou de supprimer des domaines.  
   - **Criticité :** Moyenne (affecte les évolutions structurelles).  

3. **RID Master :**  
   - **Impact :** Impossible de créer de nouveaux objets si les pools de RID sont épuisés.  
   - **Criticité :** Haute (impact direct sur la création d'objets).  

4. **PDC Emulator :**  
   - **Impact :**  
     - Perturbation des changements de mots de passe.  
     - Dégradation de la synchronisation de l’heure.  
     - Problèmes avec les anciens systèmes.  
   - **Criticité :** Haute (affecte les authentifications et la sécurité).  

5. **Infrastructure Master :**  
   - **Impact :** Références incorrectes dans les environnements multi-domaines.  
   - **Criticité :** Moyenne (affecte les environnements complexes).  

---

## **4. Stratégies pour Minimiser les Impacts**

1. **Redondance des contrôleurs de domaine :**  
   Déployer plusieurs Domain Controllers pour assurer la continuité.  

2. **Surveillance proactive :**  
   Utiliser des outils pour détecter les défaillances des rôles FSMO.  

3. **Procédures de transfert rapide :**  
   Former les équipes à transférer ou saisir les rôles FSMO via PowerShell ou NTDSUtil.  

4. **Sauvegardes régulières :**  
   Planifier des sauvegardes complètes incluant les données Active Directory.  

5. **Répartition des rôles FSMO :**  
   Héberger les rôles sur plusieurs serveurs pour réduire les risques.  

6. **Plan de continuité d’activité (PCA) :**  
   Documenter et tester les scénarios de basculement.  

7. **Configuration des sites Active Directory :**  
   Limiter les impacts en répartissant les rôles selon les besoins géographiques.

--- 

Ce guide offre une vue complète des rôles FSMO, de leurs impacts et des stratégies pour renforcer la résilience de l’infrastructure Active Directory.

## Bibliographie
* https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/view-transfer-fsmo-roles
