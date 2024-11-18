# Groupe 11 
* Delcroix Brice
* Istas Loan
* Delcorte Maxime

# Table des matières
1. [Introduction](#introduction)
2. [Prérequis](#prérequis)
   - [Préparation de l'espace de stockage](#préparation-de-lespace-de-stockage)
   - [Installation de Windows Server](#installation-de-windows-server)
3. [Configuration du domaine](#configuration-du-domaine)
4. [Gestion de l'Active Directory](#gestion-de-lactive-directory)
   - [Création des Organizational Units (OU)](#création-des-organizational-units-ou)
   - [Ajout d'utilisateurs et de groupes](#ajout-dutilisateurs-et-de-groupes)
   - [Ajout du poste client au domaine](#ajout-du-poste-client-au-domaine)
5. [Gestion des stratégies de domaine](#gestion-des-stratégies-de-domaine)
   - [Configuration des GPO](#configuration-des-gpo)
6. [Questions et Réponses](#questions-et-réponses)
7. [Références](#références)

# Introduction & Mise en Contexte

Dans ce laboratoire, nous allons explorer et configurer le service **Active Directory** (AD) sur un environnement virtualisé. Ce laboratoire fait suite aux exercices précédents où l'infrastructure était composée de trois machines virtuelles :

- **VM1** : Située dans le VLAN 111, cette machine Debian jouait le rôle d'un serveur standard.
- **VM2** : Située dans le VLAN 112, une machine Debian utilisée comme poste client.
- **VM0** : Un routeur Linux, assurant la communication entre les VLANs.

Pour ce laboratoire, nous allons modifier cette configuration en réassignant les rôles des machines :

- **VM1** devient **VM1-Server** : 
  - Elle sera migrée vers Windows Server.
  - Elle hébergera les services principaux suivants : **Active Directory Domain Services (AD DS)**, **DHCP**, et **DNS**.
  - Cette machine restera dans le VLAN 111.

- **VM2** devient **VM2-Client** : 
  - Elle sera également migrée vers un système d'exploitation Windows.
  - Cette machine restera dans le VLAN 112 et jouera le rôle de poste client pour tester et valider l'intégration dans le domaine AD.

La machine **VM0** conservera son rôle de routeur, permettant aux deux VLANs de communiquer entre eux, tout en maintenant une séparation logique du réseau.

Ces modifications nous permettront de déployer un environnement Active Directory fonctionnel tout en respectant la segmentation réseau existante, avec une configuration assurant la communication et l'interopérabilité entre les machines.

Voici une version révisée et enrichie du point "Prérequis" pour le wiki :

---

# Prérequis

Dans ce laboratoire, nous allons manipuler des ISO relativement volumineux. Il est donc essentiel de libérer de l’espace de stockage inutilisé pour éviter tout problème de capacité.

Avant le [Laboratoire 2 : Clustering et SAN](https://github.com/IchikyOtsu/Administration-ReseauxIII/wiki/Labo-2-:-Clustering-et-SAN-Documentation), les disques de nos machines virtuelles étaient stockés sur un espace de stockage **ZFS** configuré en miroir (RAID 1). Depuis, nous avons migré ces disques vers un espace de stockage partagé, rendant l’ancien pool ZFS obsolète. 

Cependant, avant de supprimer cet espace, **assurez-vous que toutes les VMs ont bien été migrées vers le stockage partagé**. Lors de la migration (comme décrit dans les précédents wikis), veillez à sélectionner le nouvel espace partagé entre les deux hyperviseurs. Si cette étape n’est pas correctement réalisée, les données restantes sur le ZFS seront perdues.

## Libération de l’espace de stockage ZFS

### 1. Suppression de la référence au ZFS dans le stockage
Dans **Datacenter > Storage**, supprimez le stockage ZFS existant (dans cet exemple, nommé "VMs").

![Suppression ZFS](https://github.com/user-attachments/assets/4bdf4c4b-0947-4d72-8765-1af40610b044)

### 2. Suppression du pool ZFS
Le pool ZFS peut être supprimé de deux manières :

#### Via l'interface graphique :
- Accédez à **Disks > ZFS** sur le premier hyperviseur (par exemple, **hyp-111**).
- Supprimez le pool ZFS en sélectionnant l’option correspondante.

![Suppression Pool ZFS via GUI](https://github.com/user-attachments/assets/ecfa0ef7-693e-4da6-af0b-aade6155f05d)

#### Via la ligne de commande :
- Ouvrez le shell de l’hyperviseur.
- Listez les pools ZFS disponibles :
  ```bash
  zpool list
  ```
  ![Commande zpool list](https://github.com/user-attachments/assets/4272695f-7072-4355-b28d-74cc6ad85ff8)
- Détruisez le pool ZFS :
  ```bash
  zpool destroy VMs
  ```
  ![Commande zpool destroy](https://github.com/user-attachments/assets/d8b9cf41-f642-4c57-992d-8bfa8649aba2)

### 3. Nettoyage des disques utilisés par ZFS
Pour réutiliser les disques ayant servi au pool ZFS :
- Allez dans **Disks**.
- Identifiez les disques marqués comme **ZFS**.
- Utilisez l’option **Wipe** pour les nettoyer et les rendre disponibles pour d’autres utilisations.

![Nettoyage Disques](https://github.com/user-attachments/assets/eb297798-d4bd-485a-b528-58a0c737789d)
![Confirmation Nettoyage](https://github.com/user-attachments/assets/c945c55f-8d7d-4f2b-aabe-7e6cf66833e0)

> **Remarque** : Le disque affiché dans l’exemple (**/dev/vdb1**) peut ne plus être en ZFS si le screenshot a été pris après les manipulations.


## Création d’un nouvel espace de stockage

Une fois les disques nettoyés, vous pouvez les réutiliser pour créer un nouveau stockage, par exemple pour stocker les fichiers ISO nécessaires à ce laboratoire.

1. Accédez à **Disks > Directory** dans l’interface de l’hyperviseur.
2. Créez un nouveau répertoire, par exemple nommé **AD**.

![Création Directory AD](https://github.com/user-attachments/assets/046c478d-f811-4107-8211-fefa2cc9d40e)
![Configuration Directory AD](https://github.com/user-attachments/assets/6bdcdeee-6ba1-4216-ac36-111bc6cf6249)

### Référencement dans le Datacenter
La création du répertoire génère automatiquement une référence dans **Datacenter > Storage**. Si cela ne se fait pas, ajoutez manuellement un nouvel espace de stockage de type **Directory**, en spécifiant le chemin du répertoire créé (par exemple, **/mnt/pve/AD**).

![Référencement Storage AD](https://github.com/user-attachments/assets/6e1c2cf7-b58d-4056-a63c-0c1b18cb891c)




## Installation de Windows Server
1. Déployer deux machines virtuelles :
   - Une pour le serveur (Domain Controller).
   - Une pour le poste client.

![Capture d'écran 2024-11-15 191449](https://github.com/user-attachments/assets/d1ac1739-474c-42cf-93ae-b379d41e051d)

![Capture d'écran 2024-11-15 192734](https://github.com/user-attachments/assets/a56b71c0-77d2-4da9-9c72-632b0bf178e7)

![Capture d'écran 2024-11-15 194219](https://github.com/user-attachments/assets/fae5dec8-2961-4e51-bfa4-d103ef1a6024)

![Capture d'écran 2024-11-15 204504](https://github.com/user-attachments/assets/ee685f40-224d-435c-8fbf-5b90256c4ee8)

![Capture d'écran 2024-11-15 204725](https://github.com/user-attachments/assets/af112376-8c82-4801-92c9-a6bec96d002a)

![Capture d'écran 2024-11-15 205523](https://github.com/user-attachments/assets/04b02045-030c-4fb0-9444-0935c0d622c8)

![Capture d'écran 2024-11-15 210042](https://github.com/user-attachments/assets/fa0a7147-8678-4838-bcf8-b12b8011f2be)

![Capture d'écran 2024-11-17 155237](https://github.com/user-attachments/assets/f5d40ce0-4138-4776-9761-17b3210b5965)

![Capture d'écran 2024-11-15 211602 (1)](https://github.com/user-attachments/assets/0fb43845-c98b-44d3-9d86-fa59e487f87d)

2. Configurer les réseaux et VLANs un routeur Linux.
3. Installation de Windows Server 2022 :
   - Assurez-vous de disposer des drivers virtio pour Windows.
   - Liens vers les ressources nécessaires :
     - [Virtio ISO](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)
     - [Windows Server 2022](https://info.microsoft.com/ww-landing-windows-server-2022.html)

![Capture d'écran 2024-11-17 154151](https://github.com/user-attachments/assets/34302f64-4c85-417c-b21f-eeeeb7e8b9bc)

![Capture d'écran 2024-11-17 154200](https://github.com/user-attachments/assets/8f24f3b3-8d8f-49ee-8ed1-c5819525564b)

![Capture d'écran 2024-11-17 154206](https://github.com/user-attachments/assets/a7cd727b-0cd9-46af-8b02-718b34539a95)

![Capture d'écran 2024-11-17 154217](https://github.com/user-attachments/assets/dca2b374-86d9-4e57-a81f-5a6eae12aa67)

![Capture d'écran 2024-11-15 214500](https://github.com/user-attachments/assets/5601b689-44d5-4d64-9d34-9ef06b2e1658)

![Capture d'écran 2024-11-15 214533](https://github.com/user-attachments/assets/7256926d-ebfb-41b6-9dd6-6e47b51b6f21)

![Capture d'écran 2024-11-15 214515](https://github.com/user-attachments/assets/8eaadb39-4401-4b8a-a049-10bd5a4d9a9d)

---

### Configuration du domaine
1. Modifier le nom du serveur et configurer le fuseau horaire.

![Capture d'écran 2024-11-17 161107](https://github.com/user-attachments/assets/dc79f45d-3884-4859-a92d-fbe4d22d5bbd)

2. Attribuer une adresse IP statique.

![Capture d'écran 2024-11-15 215838](https://github.com/user-attachments/assets/083a4323-a9b4-4fbe-b9d8-d14e0051ba5b)

3. Installer les rôles et fonctionnalités :
   - Active Directory Domain Services

![Capture d'écran 2024-11-15 220249](https://github.com/user-attachments/assets/afac00cc-9c8e-4fcc-b62a-1494f020de95)

   - DNS  

![Capture d'écran 2024-11-17 163044](https://github.com/user-attachments/assets/9f64eda6-d63f-4ae8-b28e-48f7525cf17e)

![Capture d'écran 2024-11-17 162750](https://github.com/user-attachments/assets/1d461865-3086-42e5-9708-8e76ec2f7c8e)

   - DHCP

![Capture d'écran 2024-11-15 223617](https://github.com/user-attachments/assets/3d8bcd96-af74-4f65-9098-651b003c810a)

![Capture d'écran 2024-11-17 145954](https://github.com/user-attachments/assets/d8e2ee09-d4a9-44d0-a8dd-eb2c804ae2ce)

![Capture d'écran 2024-11-17 152147](https://github.com/user-attachments/assets/80757e5e-97bc-4685-b7ee-9a891685665d)

![Capture d'écran 2024-11-17 161816](https://github.com/user-attachments/assets/5b1480fb-50ed-4408-b40f-c9d3cdad3e72)

   - File sharing  

![Capture d'écran 2024-11-17 171439](https://github.com/user-attachments/assets/98cc7b80-73db-4d0e-84a9-0e6b94610124)

![Capture d'écran 2024-11-17 172054](https://github.com/user-attachments/assets/caa199ad-bc39-4e6f-9299-7cb7748629db)

4. Promouvoir le serveur en tant que Domain Controller avec un domaine sous le TLD `formation.lab`.
5. Vérifications :
   - `dcdiag`
   - `dcdiag /test:DNS`

---

### Gestion de l'Active Directory

#### Création des Organizational Units (OU)
- Créer trois OU :
  - Utilisateurs
  - Groupes
  - Ordinateurs

![Capture d'écran 2024-11-15 222143](https://github.com/user-attachments/assets/93762524-eaa5-48ce-bab3-2a0c0e79bcef)

![Capture d'écran 2024-11-17 150415](https://github.com/user-attachments/assets/4be31457-5536-4047-9403-673a95058740)

![Capture d'écran 2024-11-17 150949](https://github.com/user-attachments/assets/0cbdb869-5853-4dfa-a00a-9a73653734e2)

#### Ajout d'utilisateurs et de groupes
- Créer un utilisateur (nos utilisateurs) dans l’OU "Utilisateurs".
- Créer un groupe "Etudiants" dans l’OU "Groupes" et ajouter l’utilisateur.

#### Ajout du poste client au domaine
1. Configurer le serveur AD comme DNS pour le poste client.
2. Joindre le domaine.
3. Déplacer la machine dans l’OU "Ordinateurs".
4. Vérifier l’accès utilisateur.

![lol](https://github.com/user-attachments/assets/944f48f9-b41e-4511-ad92-7d254dc77de6)

![Capture d'écran 2024-11-17 161238](https://github.com/user-attachments/assets/a4e8e0bb-8da3-428f-84db-800022080b32)

---

### Gestion des stratégies de domaine

#### Configuration des GPO
- Paramètres NTP.
- Politique de complexité des mots de passe.
- Autorisation RDP pour le groupe "Etudiants".

---

### Questions et Réponses
1. **FSMO :** Définition et explications.
2. **GPO :** Description et utilité.
3. **Groupes :** Différences entre Security Group et Distribution Group, et les scopes possibles.

---

### Références
1. [Documentation Active Directory de M. Batugowski](#)
2. [Tutoriel VLAN et sous-réseaux](#)
3. [Labo 3 - AD](https://moodle.ephec.be/pluginfile.php/801939/mod_resource/content/0/Labo3-Active%20Directory.pdf)

### Problèmes

![Capture d'écran 2024-11-15 213507](https://github.com/user-attachments/assets/731a4a21-4f11-43dc-8d7d-e9816a812cf0)

![Capture d'écran 2024-11-17 152319](https://github.com/user-attachments/assets/21d0dad9-10f9-4d32-ba95-c2c47ad6331b)

![Capture d'écran 2024-11-17 150452](https://github.com/user-attachments/assets/bc6b2a95-3501-463f-bcd8-423ce0875e72)

![Capture d'écran 2024-11-15 221056](https://github.com/user-attachments/assets/8bbe9266-fe50-4765-b3d8-d9696bd23432)

 