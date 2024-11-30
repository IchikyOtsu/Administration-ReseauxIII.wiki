# Groupe 11  
* Delcroix Brice  
* Istas Loan  
* Delcorte Maxime  

## Introduction & Mise en Contexte 
Ce laboratoire a pour objectif d’examiner les rôles FSMO (Flexible Single Master Operations) dans Active Directory, en mettant en évidence les conséquences de leur indisponibilité ainsi que les étapes requises pour leur transfert entre différents contrôleurs de domaine.  
Nous avons installé une machine Debian à l’aide d’un bootloader, qui a permis de configurer un serveur Active Directory grâce à l’ISO de Windows.  

> **Remarque** : La configuration initiale du contrôleur de domaine et de l’Active Directory est documentée dans le [wiki du TP3](https://github.com/IchikyOtsu/Administration-ReseauxIII/wiki/Labo-3-:-Active-Directory).

## Préparation  
### Mise en place du second contrôleur de domaine  
1. Ajoutez un deuxième contrôleur de domaine à votre infrastructure existante.  
2. Configurez deux domaines distincts dans la forêt pour permettre les expérimentations demandées.

## Étapes des Scénarios FSMO  

### Étape 1. Schema Master  
- **Contexte :** Le contrôleur de domaine possédant le rôle de **Schema Master** est hors ligne.  

- **Procédure :**  

- **Observations :**   
  - Pourquoi est-il impossible de modifier le schéma dans cette situation ?  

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

  - Étapes et résultats observés :  

### Étape 4. PDC Emulator  
- **Contexte :** Le rôle de **PDC Emulator** est hors ligne.  
- **Procédure :**  

- **Observations :**  
  - Pourquoi les changements de mot de passe peuvent-ils échouer ?  

  - Étapes et résultats observés :  

### Étape 5. Infrastructure Master  
- **Contexte :** Le contrôleur de domaine possédant le rôle d'**Infrastructure Master** est éteint.  
- **Procédure :**  

- **Observations :**  
  - Pourquoi les références aux objets déplacés peuvent-elles ne pas être mises à jour correctement ?  

  - Étapes et résultats observés :  

### Étape 6. Failover des rôles FSMO  
- **Contexte :** Choisissez deux **rôles FSMO** et transférez-les sur un autre contrôleur de domaine.  
- **Procédure :**  

- **Observations :**  
  - Quels sont les impacts de la panne de chaque rôle FSMO ?  

  - Quelles stratégies pourriez-vous mettre en place pour minimiser ces impacts dans une organisation ?  
