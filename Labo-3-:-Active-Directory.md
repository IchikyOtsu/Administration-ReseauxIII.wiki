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

Voici une version corrigée et enrichie pour le wiki : 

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

## Prérequis

#### Préparation de l'espace de stockage
- Suppression et création d'un nouvel espace de stockage de type "Directory".
- Activation du contenu ‘ISO image’ sur Datacenter.

#### Installation de Windows Server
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

 