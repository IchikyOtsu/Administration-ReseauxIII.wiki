# Groupe 11  
* Delcroix Brice  
* Istas Loan  
* Delcorte Maxime  

## Introduction & Mise en Contexte 
Ce laboratoire a pour objectif d’examiner les rôles FSMO (Flexible Single Master Operations) dans Active Directory, en mettant en évidence les conséquences de leur indisponibilité ainsi que les étapes requises pour leur transfert entre différents contrôleurs de domaine.  


> **Remarque** : La configuration initiale du contrôleur de domaine et de l’Active Directory est documentée dans le [wiki du TP3](https://github.com/IchikyOtsu/Administration-ReseauxIII/wiki/Labo-3-:-Active-Directory).

## Préparation  
### Mise en place du second contrôleur de domaine  
Nous avons installé une machine Debian à l’aide d’un bootloader, qui a permis de configurer un serveur Active Directory grâce à l’ISO de Windows.  


## Changer les rôles en ligne de commande
Ouvrez powershell dans server manager et tapez les commandes
``` bash
ntdsutil
roles
connect to server DC-SRV0X #choisissez le numéro de celui qui doit RECEVOIR les rôles
quit
```

Choisissez le rôle à transférer : 
```bash 
transfer schema master
transfer naming master
transfer rid master
transfer pdc
transfer infrastructure master
```


## Commandes utiles 

Vérifier les rôles FSMO actuels :

Ouvrez powershell dans server manager,
```bash
netdom query fsmo
```

# Scénarios FSMO

## Étape 1. Schema Master

### Contexte
Le Domain Controller possédant le rôle de **Schema Master** est hors ligne.

### Procédure
1. **Éteignez le Domain Controller détenant le rôle de Schema Master.**
2. **Tentez d'ajouter un nouvel attribut au schéma Active Directory en utilisant ADSI Edit.**

### Observations
- **Pourquoi est-il impossible de modifier le schéma dans cette situation ?**
  - Le Schema Master est responsable de la gestion des modifications du schéma. Lorsqu'il est hors ligne, aucune modification ne peut être effectuée, car il valide l'unicité des noms de domaine dans la forêt.
- **Résultats observés :**
  - Impossible d'ajouter ou de modifier des attributs dans le schéma Active Directory.
  - Erreur indiquant que le Schema Master est indisponible.

## Étape 2. Domain Naming Master

### Contexte
Le rôle de **Domain Naming Master** est inaccessible.

### Procédure
1. **Éteignez le Domain Controller détenant le rôle de Domain Naming Master.**
2. **Essayez d'ajouter un nouveau domaine à la forêt en utilisant l'outil "Active Directory Domains and Trusts".**

### Observations
- **Pourquoi la création d’un nouveau domaine échoue-t-elle ?**
  - Le Domain Naming Master est responsable de la gestion des noms de domaine dans la forêt. Sans ce rôle, il est impossible d'ajouter ou de supprimer des domaines.
- **Résultats observés :**
  - Impossible d'ajouter un nouveau domaine à la forêt.
  - Erreur indiquant que le Domain Naming Master est indisponible.

## Étape 3. RID Master

### Contexte
Le rôle de **RID Master** est indisponible.

### Procédure
1. **Éteignez le Domain Controller détenant le rôle de RID Master.**
2. **Tentez de créer dix nouveaux utilisateurs via l'outil "Active Directory Users and Computers".**

### Observations
- **Pourquoi la création de nouveaux utilisateurs peut-elle échouer ?**
  - Le RID Master est responsable de l'allocation des pools d'identifiants relatifs (RID) aux contrôleurs de domaine. Si ce rôle est hors ligne, il est impossible de créer de nouveaux utilisateurs, groupes ou ordinateurs.
- **Étapes et résultats observés :**
  - Impossible de créer de nouveaux utilisateurs.
  - Erreur indiquant que le RID Master est indisponible.

## Étape 4. PDC Emulator

### Contexte
Le rôle de **PDC Emulator** est hors ligne.

### Procédure
1. **Éteignez le Domain Controller détenant le rôle de PDC Emulator.**
2. **Essayez de changer le mot de passe d'un utilisateur et vérifiez la propagation du changement.**

### Observations
- **Pourquoi les changements de mot de passe peuvent-ils échouer ?**
  - Le PDC Emulator est responsable de la synchronisation des mots de passe et des horloges dans le domaine. Sans ce rôle, les changements de mot de passe peuvent ne pas être propagés correctement.
- **Étapes et résultats observés :**
  - Les changements de mot de passe peuvent ne pas être propagés correctement.
  - Erreur indiquant que le PDC Emulator est indisponible.

## Étape 5. Infrastructure Master

### Contexte
Le Domain Controller possédant le rôle d'**Infrastructure Master** est éteint.

### Procédure
1. **Éteignez le Domain Controller détenant le rôle d'Infrastructure Master.**
2. **Déplacez un objet (par exemple, un utilisateur) entre deux domaines différents de la forêt.**
3. **Vérifiez les références aux objets déplacés en utilisant ADSI Edit.**

### Observations
- **Pourquoi les références aux objets déplacés peuvent-elles ne pas être mises à jour correctement ?**
  - L'Infrastructure Master est responsable de la mise à jour des références aux objets d'autres domaines. Sans ce rôle, les références peuvent ne pas être mises à jour correctement.
- **Étapes et résultats observés :**
  - Les références aux objets déplacés peuvent ne pas être mises à jour correctement.
  - Erreur indiquant que l'Infrastructure Master est indisponible.

## Étape 6. Failover des rôles FSMO

### Contexte
Choisir deux **rôles FSMO** et les transférer sur un autre Domain Controller.

### Procédure
1. **Ouvrez une invite de commande en tant qu'administrateur.**
2. **Lancez `ntdsutil` :**
   ```shell
   ntdsutil
   ```
3. **Accédez au contexte des rôles FSMO :**
   ```shell
   roles
   ```
4. **Connectez-vous au contrôleur de domaine cible :**
   ```shell
   connections
   connect to server nom_du_nouveau_dc
   ```
   Remplacez `nom_du_nouveau_dc` par le nom du contrôleur de domaine cible.
5. **Quittez le contexte des connexions :**
   ```shell
   quit
   ```
6. **Transférez les rôles FSMO :**
   - Pour le Schema Master :
     ```shell
     transfer schema master
     ```
   - Pour le Domain Naming Master :
     ```shell
     transfer naming master
     ```
   - Pour le RID Master :
     ```shell
     transfer rid master
     ```
   - Pour le PDC Emulator :
     ```shell
     transfer pdc
     ```
   - Pour l'Infrastructure Master :
     ```shell
     transfer infrastructure master
     ```
7. **Quittez `ntdsutil` :**
   ```shell
   quit
   ```

### Observations
- **Quels sont les impacts de la panne de chaque rôle FSMO ?**
  - **Schema Master :** Impossible de modifier le schéma.
  - **Domain Naming Master :** Impossible d'ajouter ou de supprimer des domaines.
  - **RID Master :** Impossible de créer de nouveaux utilisateurs, groupes ou ordinateurs.
  - **PDC Emulator :** Les changements de mot de passe peuvent ne pas être propagés correctement.
  - **Infrastructure Master :** Les références aux objets déplacés peuvent ne pas être mises à jour correctement.
- **Quelles stratégies pourriez-vous mettre en place pour minimiser ces impacts dans une organisation ?**
  - **Redondance :** Avoir plusieurs contrôleurs de domaine pour chaque rôle FSMO.
  - **Surveillance :** Mettre en place une surveillance proactive des contrôleurs de domaine.
  - **Documentation :** Documenter les procédures de basculement des rôles FSMO.
  - **Tests réguliers :** Effectuer des tests réguliers de basculement des rôles FSMO pour s'assurer que les procédures fonctionnent correctement.

