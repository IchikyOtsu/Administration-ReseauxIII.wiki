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

## Scénarios FSMO  

### Étape 1. Schema Master  
- **Contexte :** Le Domain Controller possédant le rôle de **Schema Master** est hors ligne.  

- **Procédure :**  

- **Observations :**   
  - Pourquoi est-il impossible de modifier le schéma dans cette situation ?  
Le Schema Master est responsable de la gestion des modifications du schéma. Lorsqu'il est hors ligne, aucune modification ne peut être effectuée, car il valide l'unicité des noms de domaine dans la forêt.
  - Résultats observés :  

### Étape 2. Domain Naming Master  
- **Contexte :** Le rôle de **Domain Naming Master** est inaccessible.  
- **Procédure :**  

- **Observations :**  
  - Pourquoi la création d’un nouveau domaine échoue-t-elle ?  

  - Résultats observés :  

### Étape 3. RID Master  
- **Contexte :** Le rôle de **RID Master** est indisponible.  
- **Procédure :**  

- **Observations :**  
  - Pourquoi la création de nouveaux utilisateurs peut-elle échouer ?  
La création de nouveaux utilisateurs échoue lorsque le RID Master est indisponible, car il est responsable de l’attribution des RIDs. Si ce rôle est hors ligne, il est impossible de créer de nouveaux utilisateurs.
  - Étapes et résultats observés :  

### Étape 4. PDC Emulator  
- **Contexte :** Le rôle de **PDC Emulator** est hors ligne.  
- **Procédure :**  

- **Observations :**  
  - Pourquoi les changements de mot de passe peuvent-ils échouer ?  

  - Étapes et résultats observés :  

### Étape 5. Infrastructure Master  
- **Contexte :** Le Domain Controller possédant le rôle d'**Infrastructure Master** est éteint.  
- **Procédure :**  

- **Observations :**  
  - Pourquoi les références aux objets déplacés peuvent-elles ne pas être mises à jour correctement ?  

  - Étapes et résultats observés :  

### Étape 6. Failover des rôles FSMO  
- **Contexte :** Choisir deux **rôles FSMO** et les transférer sur un autre Domain Controller.  
- **Procédure :**  

- **Observations :**  
  - Quels sont les impacts de la panne de chaque rôle FSMO ?  

  - Quelles stratégies pourriez-vous mettre en place pour minimiser ces impacts dans une organisation ?  
