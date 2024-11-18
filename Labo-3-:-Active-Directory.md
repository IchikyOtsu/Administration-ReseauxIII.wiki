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

# Prérequis

Avant de débuter la configuration de l'Active Directory, il est essentiel de préparer notre environnement de stockage. Dans ce laboratoire, nous aurons besoin de libérer de l'espace pour télécharger et stocker des fichiers ISO volumineux. Ce processus s’appuie sur les étapes précédentes décrites dans les laboratoires antérieurs.

## Libération de l'espace ZFS

Lors du [laboratoire 2 : Clustering et SAN](https://github.com/IchikyOtsu/Administration-ReseauxIII/wiki/Labo-2-:-Clustering-et-SAN-Documentation), nous avons migré les disques de nos machines virtuelles (VMs) vers un espace de stockage partagé entre deux hyperviseurs. Avant cette migration, les disques étaient stockés sur un espace de type **ZFS** constitué de deux disques. Ces disques ne sont désormais plus utilisés pour le stockage actif et peuvent être libérés.

Cependant, avant de supprimer le stockage ZFS, assurez-vous que toutes les VMs ont été migrées avec succès vers l’espace de stockage partagé. Cette étape est cruciale, car la suppression prématurée du stockage ZFS entraînerait une perte définitive des données restantes.

Pendant la migration (comme montré dans les tutoriels précédents), il sera demandé de sélectionner l’espace de stockage cible. Veillez à choisir l’espace partagé entre les deux hyperviseurs.


### Étape 1 : Suppression des références au stockage ZFS

1. Rendez-vous dans **Datacenter > Storage**.
2. Identifiez le stockage ZFS à supprimer (nommé ici "VMs").
3. Supprimez ce stockage en cliquant sur le bouton approprié.  
   ![SuppZFS](https://github.com/user-attachments/assets/4bdf4c4b-0947-4d72-8765-1af40610b044)


### Étape 2 : Suppression du pool ZFS

#### Via l'interface graphique (GUI) :

1. Ouvrez l'interface de gestion de l’hyperviseur principal (**hyp-111**).
2. Naviguez vers **Disks > ZFS**.
3. Sélectionnez le pool ZFS et cliquez sur « Supprimer ».  
   ![SuppPoolGUI](https://github.com/user-attachments/assets/ecfa0ef7-693e-4da6-af0b-aade6155f05d)

#### Via la ligne de commande (CLI) :

1. Accédez au **Shell** de l’hyperviseur.
2. Listez les pools ZFS existants avec la commande :  
   ```bash
   zpool list
   ```
   ![zpoollist](https://github.com/user-attachments/assets/4272695f-7072-4355-b28d-74cc6ad85ff8)
3. Détruisez le pool ZFS avec :  
   ```bash
   zpool destroy VMs
   ```
   ![zpooldes](https://github.com/user-attachments/assets/d8b9cf41-f642-4c57-992d-8bfa8649aba2)


### Étape 3 : Nettoyage des disques utilisés pour ZFS

Les disques utilisés pour le pool ZFS doivent être nettoyés avant de pouvoir être réutilisés.

1. Accédez à **Disks** dans l'interface de l’hyperviseur.
2. Identifiez les disques marqués comme **ZFS** dans la colonne Usage.
3. Effectuez un « Wipe » (nettoyage) sur chacun de ces disques pour les réinitialiser.  
   ![wipe](https://github.com/user-attachments/assets/eb297798-d4bd-485a-b528-58a0c737789d)  
   ![wipe2](https://github.com/user-attachments/assets/c945c55f-8d7d-4f2b-aabe-7e6cf66833e0)

Note : Le disque `/dev/vdb1` apparaît ici comme étant occupé par une configuration actuelle, mais dans votre cas, il devrait être marqué comme **ZFS**. Le screen prend une configuration future.


### Étape 4 : Création d’un nouvel espace de stockage

Une fois les disques nettoyés, vous pouvez en utiliser un pour créer un nouvel espace de stockage destiné à l'Active Directory.

1. **Créer un répertoire sur le disque :**
   - Accédez à **Disks > Directory** dans l’interface de l’hyperviseur.
   - Créez un nouveau répertoire que vous nommez, par exemple, **AD**.  
     ![AD](https://github.com/user-attachments/assets/046c478d-f811-4107-8211-fefa2cc9d40e)
     ![AD](https://github.com/user-attachments/assets/c52bfa92-507e-412c-b345-4e82bb016d13)

2. **Ajouter une référence dans Datacenter :**
   - La création du répertoire génère automatiquement une référence dans **Datacenter > Storage**.
   - Si ce n’est pas le cas, ajoutez manuellement un stockage de type **Directory** en spécifiant le chemin du répertoire créé (ex. : `/mnt/pve/AD`).  
     ![StorAD](https://github.com/user-attachments/assets/6e1c2cf7-b58d-4056-a63c-0c1b18cb891c)

## Télécharger les ISO Windows

Pour préparer l'installation des machines Windows nécessaires à ce laboratoire, nous devons télécharger deux fichiers ISO :

1. L'image ISO de **Windows Server 2022**.
2. Les drivers **virtio**, indispensables pour le matériel virtuel.

### Étape 1 : Télécharger l'ISO de Windows Server 2022

1. Accédez à l'onglet **Folder View** de votre interface Proxmox.
2. Allez dans **Storage > AD > ISO Images** (ou tout autre espace de stockage que vous avez configuré pour les ISOs).
3. Cliquez sur **Download from URL**.
4. Collez le lien suivant dans le champ prévu :  
   [Télécharger l'ISO Windows Server](https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US).
5. Cliquez sur **Query URL**, puis sur **Download** pour lancer le téléchargement.  
   Cela ajoutera l'ISO de Windows Server 2022 à votre espace de stockage.  
   ![ISO](https://github.com/user-attachments/assets/8943ac3d-c2de-4bc1-9628-ce176b63eaf3)

### Étape 2 : Télécharger les drivers virtio

Puisque nous utilisons un matériel virtuel basé sur **virtio** (recommandé pour une meilleure performance et compatibilité), Windows aura besoin des drivers spécifiques pour reconnaître ce matériel.

1. Toujours dans **Storage > AD > ISO Images**, cliquez à nouveau sur **Download from URL**.
2. Collez le lien suivant dans le champ :  
   `https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso`
3. Cliquez sur **Query URL**, puis sur **Download** pour télécharger les drivers virtio.  
   `https://github.com/user-attachments/assets/f5f21c85-78d7-4a2d-bc3a-1719974c9a01`
 ![ADISO](https://github.com/user-attachments/assets/f5f21c85-78d7-4a2d-bc3a-1719974c9a01)
### Notes importantes

- **Windows Server ISO** : Ce fichier contient le système d'exploitation que nous utiliserons pour configurer **VM1-Server**.
- **Drivers virtio ISO** : Vous devrez insérer cet ISO lors de l'installation de Windows pour fournir les drivers nécessaires à la reconnaissance du matériel virtuel (disques, cartes réseau, etc.).

# Configuration du Domain Controller VM1-Server
Notre VM1-Server est encore sous Linux. Nous allons utiliser le bootloader déjà présent pour installer Windows Server 2022. Cette partie détaille la configuration étape par étape, en tenant compte des erreurs potentielles et des conseils associés.

## Configuration du Hardware et des options

### Hardware
1. **Ajout de deux lecteurs CD/DVD** :
   - Accédez à **VM1 > Hardware**.
   - Ajoutez deux lecteurs CD/DVD :
     - L’un pointant vers l’ISO de **Windows Server 2022**.
     - L’autre pointant vers l’ISO des drivers **virtio**.

![ADW](https://github.com/user-attachments/assets/935bce26-c0ff-47a9-bf08-a802fd5c98d4)
![ADV](https://github.com/user-attachments/assets/59c48917-b59a-4976-a591-852f392d55e9)
![HARD](https://github.com/user-attachments/assets/f26b2ee5-f8bd-462c-ae2d-09a3687c757b)

2. **Ajustement de la taille du disque dur** :
   - Cliquez sur le disque dur dans **Hardware**.
   - Sélectionnez **Disk action > Resize**.
   - Ajoutez 40 Go supplémentaires. Veillez à ne pas dépasser 50 Go.

![Resize](https://github.com/user-attachments/assets/2e8b755a-c455-4700-af0d-aac9b9397b27)

3. **Modification du paramètre Display** :
   - Toujours dans l’onglet **Hardware**, modifiez le paramètre **Display**.
   - Sélectionnez **SPICE** pour permettre une meilleure gestion de l’affichage et des touches sous Windows.

![Spice](https://github.com/user-attachments/assets/7489ad7e-57ea-4c17-933a-2cacd87be978)

### Option 
1. **Ordre de démarrage (Boot Order)** :
   - Allez dans **VM1 > Options**.
   - Modifiez l'ordre de démarrage pour que :
     - L’ISO de Windows soit prioritaire.
     - L’ISO des drivers virtio soit en second.
   - Cette configuration permet de démarrer directement sur l’installation de Windows lors du lancement de la VM.

> **Note :** Des ajustements supplémentaires seront effectués dans cet onglet pour résoudre d'éventuels problèmes après l’installation.

![BootOr](https://github.com/user-attachments/assets/61729e3d-87e5-4188-a36d-f714d9149ed4)

## Installation de l'OS Windows Server 2022

Nous pouvons maintenant démarrer la VM. Selon la configuration, la VM peut réagir différemment :

1. **Choix de boot** :
   - Si la VM propose directement un choix de boot et que l’ISO de Windows est en premier, choisissez-le.

2. **Aucun choix de boot** :
   - Si rien n’est proposé, appuyez sur **F12** dès l’apparition du logo Proxmox pour accéder au menu de démarrage.

Dans les deux cas, après un chargement, une page similaire à celle-ci apparaîtra. Cela indique que le processus est en bonne voie :

![loading](https://github.com/user-attachments/assets/4c6b20f0-eaff-4f0c-9ce1-71bee2708ace)
![image](https://github.com/user-attachments/assets/643be22b-7826-4d0f-a798-75e4d5e82e7e)

### Problème de décalage de souris avec SPICE
Vous pouvez rencontrer un décalage entre votre souris et celle de Windows à cause de SPICE. Consultez cette section pour résoudre ce problème : [Troubleshooting SPICE](https://github.com/IchikyOtsu/Administration-ReseauxIII/wiki/Labo-3-:-Active-Directory#affichage-spice).

### Installation pas à pas
1. **Démarrage de l’installation** :
   - Cliquez sur "Installer maintenant" et sélectionnez la version **Standard avec interface Desktop**.
   - Captures d'écran :

     ![Install](https://github.com/user-attachments/assets/54351dbc-50a2-44a3-88e8-e1029566855e)

     ![Desktop](https://github.com/user-attachments/assets/a28a1566-548d-4a78-910e-62c6006d99b8)

2. **Conditions d’utilisation** :
   - Lisez les conditions d’utilisation (évidemment) et acceptez-les.
   - Choisissez ensuite l’option **Custom Install** pour une installation personnalisée.
   - Captures d'écran :

     ![accept](https://github.com/user-attachments/assets/7babee83-0bc7-49d4-b9c4-02f039442803)

     ![Custom](https://github.com/user-attachments/assets/25ccdafc-dbf4-4465-bebe-1f0c0c8ed0e2)

3. **Chargement des drivers virtio** :
   - Comme nous utilisons du matériel virtuel non reconnu par Windows, cliquez sur **Load Driver**.
   - Cliquez sur **OK**, puis sélectionnez la version **2k22** des drivers virtio.
   - Captures d'écran :

     ![driverload](https://github.com/user-attachments/assets/3c1f272a-48fd-4975-ba80-477be711b121)

     ![2k22](https://github.com/user-attachments/assets/397c376e-58f8-4d87-961f-9316558486e8)

4. **Sélection de la partition** :
   - Choisissez la partition la plus grande (40 Go) pour l’installation.
   - Lancez l’installation.
   - Captures d'écran :

     ![Dri](https://github.com/user-attachments/assets/f5d40ce0-4138-4776-9761-17b3210b5965)

     ![Install](https://github.com/user-attachments/assets/0fb43845-c98b-44d3-9d86-fa59e487f87d)

Vous devrez ensuite choisir un mot de passe administrateur puis Windows redémarrera plusieurs fois avant de vous laisser l'accès. 

## Installation des Drivers Virtio et Configuration de l’Adresse IP
### Installation des Drivers Virtio
1. Accédez à **l’explorateur de fichiers** et ouvrez le disque virtuel **virtio-win**.
2. Sélectionnez et lancez l’installeur **x64**.

   ![x64](https://github.com/user-attachments/assets/5601b689-44d5-4d64-9d34-9ef06b2e1658)

3. Une installation se lance. Acceptez toutes les options par défaut et ne modifiez aucun paramètre pendant le processus.

   ![installVirt](https://github.com/user-attachments/assets/7256926d-ebfb-41b6-9dd6-6e47b51b6f21)

   ![waitpls](https://github.com/user-attachments/assets/8eaadb39-4401-4b8a-a049-10bd5a4d9a9d)


### Configuration de l’Adresse IP
1. Ouvrez le **Control Panel**, puis accédez à **Network & Internet > Network and Sharing Center**.
2. Une interface Ethernet devrait être affichée. Cliquez dessus, puis sélectionnez **Properties**.
3. Configurez ensuite l’adresse IP de votre Domain Controller, comme illustré ci-dessous :
   - Exemple d’adresse :
     - **IP** : 192.168.1.10
     - **Mask** : 255.255.255.0
     - **Gateway** : 192.168.1.1

   ![eth](https://github.com/user-attachments/assets/6829a457-f173-4f8e-bd50-c6b6e50d0ebb)

   ![IPDC](https://github.com/user-attachments/assets/083a4323-a9b4-4fbe-b9d8-d14e0051ba5b)


### Renommer le Domain Controller
1. Retournez dans le **Control Panel**, accédez à **System and Security > System > Advanced System Settings**.
   ![image](https://github.com/user-attachments/assets/fdd5466c-507c-4f82-8f2d-83b2817fc5e3)

2. Dans l’onglet **Computer Name**, cliquez sur **Change** pour renommer votre Domain Controller.
   - Nom choisi: **DC-SRV01**.
     - **DC** : Indique qu’il s’agit d’un contrôleur de domaine.
     - **SRV** : Spécifie que c’est un serveur.
     - **01** : Désigne qu’il s’agit du premier serveur.
   - Cliquez sur **OK**, puis redémarrez si nécessaire.

## Configuration de notre contrôleur de domaine

Nous nous sommes basés sur le tutoriel suivant : [How to Install Active Directory on Windows Server 2022](https://www.easeus.com/todo-backup-guide/how-to-install-active-directory-on-windows-server-2022.html).

### Étape 1 : Lancer l’installation des rôles
1. Lors du démarrage de Windows, ouvrez **Server Manager**.
2. Cliquez sur **Manage > Add Roles and Features**.

   ![2_Install_Active_Directory_AddRoles](https://github.com/user-attachments/assets/542dcfd8-9596-4468-81d2-dc6559e3fb71)

3. Suivez les étapes de l’assistant « Add Roles and Features Wizard ».
   - Cliquez sur **Next** pour commencer.

   ![3_Install_Active_Directory_BeforeBegin](https://github.com/user-attachments/assets/ce2e86a0-1067-46ba-8a8d-06620a92f10b)

4. **Type d’installation** :
   - Sélectionnez **Installation basée sur les rôles ou fonctionnalités**.
   - Cliquez sur **Next**.

   ![4_Install_Active_Directory_InstallationType](https://github.com/user-attachments/assets/07758421-69d1-4dd4-9c1c-4994f501df8f)

5. **Sélection du serveur** :
   - Choisissez le serveur local, par exemple **Windows Server 2022 (local)**.
   - Cliquez sur **Next**.

   ![5_Install_Active_Directory_ServerSelection](https://github.com/user-attachments/assets/2ace4fee-5853-4d79-8412-5e6778c36f4d)

### Étape 2 : Ajouter les rôles Active Directory
1. Sur la page **Server Roles**, cochez les options suivantes :
   - **Active Directory Domain Services**.
   - **DNS Server**.
   - **DHCP Server**.

   ![6_Install_Active_Directory_ServerRoles](https://github.com/user-attachments/assets/40045bb2-ab2a-454f-9bca-06786c57311d)

2. Cliquez sur **Add Features** lorsque cela vous est demandé.

   ![7_Install_Active_Directory_AddFeatures](https://github.com/user-attachments/assets/ba25cc1f-3aef-4b27-94da-16e460e4a84f)

3. Continuez à cliquer sur **Next** jusqu’à atteindre la page de résumé.

   ![9_Install_Active_Directory_ADDS](https://github.com/user-attachments/assets/0bf5aab4-45d1-43f1-989b-1cc2da6d8805)

4. Vérifiez vos sélections et lancez l’installation en cliquant sur **Install**.

   ![11__Install_Active_Directory_Installation](https://github.com/user-attachments/assets/43bb2acf-bba9-4dbf-980b-e92972d0c3d7)

### Étape 3 : Promouvoir le serveur en tant que contrôleur de domaine
1. Une fois l’installation terminée, cliquez sur **Fermer**, puis revenez à **Server Manager**.
2. Cliquez sur la notification jaune dans l’onglet **Manage** et sélectionnez **Promote this server to a domain controller**.

   ![13_Install_Active_Directory_DomainController](https://github.com/user-attachments/assets/fff0c74c-ef1d-408c-b0c4-f717c78b9f8c)

3. Dans l’assistant, sélectionnez **Add a new forest** et définissez un nom de domaine racine (ex. : **lab.local**).
   - Cliquez sur **Next**.

   ![14addnewforest](https://github.com/user-attachments/assets/077c1069-c429-42d8-9b4d-e9ccd36110e7)

4. Configurez les options par défaut, définissez un mot de passe et cliquez sur **Next**.

   ![15_Install_Active_Directory_DomainControllerOptions](https://github.com/user-attachments/assets/ad48b7e0-6b31-4aa9-9aed-b7195e11dcae)

### Étape 4 : Finaliser la configuration
1. Laissez les options par défaut pour les chemins et le nom NetBIOS.

   ![18_Install_Active_Directory_Path](https://github.com/user-attachments/assets/323ccac6-385a-4453-8249-df6fabe2d397)

2. Cliquez sur **Next** pour passer à l’installation.

   ![20_Install_Active_Directory_CheckPrerequisites](https://github.com/user-attachments/assets/a16c8f36-284b-492a-a47a-022ef8e72f66)

3. Une fois l’installation terminée, redémarrez votre serveur pour appliquer les changements.

## Configuration du serveur DHCP

Restons dans le **Server Manager**, puis dans **Tools**, sélectionnez **DHCP**. Cela ouvre l'interface de gestion du serveur DHCP.

![dhcptool](https://github.com/user-attachments/assets/fd200bdc-a90f-46ab-a14d-4391421abbbe)

1. **Créer une plage (scope)** :
   - Cliquez sur le serveur DHCP, puis sur **IPv4**.
   - Faites un clic droit et sélectionnez **New Scope**.

![newscope](https://github.com/user-attachments/assets/660f3182-e631-4094-a75c-d3600d6442a0)

1. **Créer une plage (scope)** :
   - Cliquez sur le serveur DHCP, puis sur **IPv4**.
   - Faites un clic droit et sélectionnez **New Scope**.

![name](https://github.com/user-attachments/assets/ca68fbf1-c387-4734-aee8-354424c4f624)

3. **Configurer la plage d’IP** :
   - Spécifiez la plage d’adresses IP que le serveur DHCP attribuera dans le VLAN concerné.
   - Par exemple, pour le **VLAN 111** : plage d’IP de **10.11.1.50** à **10.11.1.100**.

![range](https://github.com/user-attachments/assets/b1e65bc2-4e75-4d0a-b43f-1bd76174c2ec)

4. **Ignorer l’étape des adresses IP exclues** :
   - Passez cette étape si aucune adresse IP ne doit être exclue.

5. **Configurer la durée de bail (lease duration)** :
   - Par défaut, choisissez une durée raisonnable. 
   - Par exemple : 12 heures 

![lease](https://github.com/user-attachments/assets/e2acba99-8334-46b7-9f4f-0ed65e8a6dfb)

6. **Configurer la passerelle par défaut (default gateway)** :
   - Sélectionnez **Yes** pour configurer immédiatement la passerelle par défaut.
   - Par exemple : **10.11.1.1** pour le VLAN 111.

![yes](https://github.com/user-attachments/assets/80ac27be-8966-44c0-a242-ef1fcd73e5d7)
![dfh](https://github.com/user-attachments/assets/eb76a817-627e-4104-b00e-0a1a1dbfafef)

7. **Configurer les paramètres DNS** :
   - Entrez les informations DNS. Par exemple, l’adresse IP de votre serveur Domain Controller, qui joue également le rôle de serveur DNS.
   - Ignorez l’étape concernant le serveur WINS.

![dns](https://github.com/user-attachments/assets/0f549d4e-4d7a-49ba-bec9-4900d24d880f)

8. **Activer le scope** :
   - Une fois la configuration terminée, activez le scope pour qu’il soit fonctionnel.

### Configuration de plusieurs scopes

Notre VM se trouve dans le **VLAN 111** et le client dans le **VLAN 112**. Pour couvrir les deux réseaux, nous avons créé deux scopes :
- **Scope pour VLAN 111** : Plage d’adresses de **10.11.1.50** à **10.11.1.100**.
- **Scope pour VLAN 112** : Plage d’adresses de **10.11.2.50** à **10.11.2.100**.



## Configuration du serveur DNS
Dans cette partie, nous allons d'abord configurer une zone de recherche inversée sur notre serveur DNS lié à l'Active Directory. Ensuite, nous verrons comment créer des enregistrements PTR pour assurer la résolution inverse des adresses IP.

### Création d'une zone de recherche inversée

La **zone de recherche inversée** permet de résoudre des adresses IP en noms d'hôte, à l'inverse de la résolution classique. Par exemple, une requête DNS pour l'adresse IP `10.11.1.10` retourne le nom d'hôte correspondant. Par défaut, cette zone n'existe pas, ce qui est visible lorsqu'on utilise une commande comme `nslookup` :

![nslookup](https://github.com/user-attachments/assets/cf02c50c-24b5-41c0-bd0a-6507e48d6869)

1. **Ouvrir l'interface DNS** :
   - Dans **Server Manager**, ouvrez **Tools > DNS**.
   - Vous pouvez visualiser vos **zones de recherche directes** existantes et constater que la section des **zones de recherche inversée** est vide.

![toolDNS](https://github.com/user-attachments/assets/435d32fe-9b9d-47a6-ac1f-0e85392ff4b3)

![zrd](https://github.com/user-attachments/assets/06262703-d5d2-49af-b43e-f4a00399bca5)

![zrp](https://github.com/user-attachments/assets/6bd7f161-896a-4c08-95b8-34d07f6a2476)


2. **Créer une nouvelle zone** :
   - Faites un clic droit sur **Zones de recherche inversée** et sélectionnez **New Zone...**.

![image](https://github.com/user-attachments/assets/72c0690e-4252-44a7-8983-266e79b1086d)

3. **Configurer la zone** :
   - Sélectionnez **Primary Zone** et cochez l'option pour inscrire cette zone dans l'Active Directory.
   - Cliquez sur **Next**.

![DNSNEWZONE](https://github.com/user-attachments/assets/1b7b1b6f-8eea-4cd0-be0e-b6a9c6743bb6)

4. **Répliquer la zone** :
   - Choisissez l'option pour répliquer la zone sur l'ensemble des serveurs DNS du domaine.

![Rep](https://github.com/user-attachments/assets/7ec08040-a815-4b72-8af2-ed0b129e2a01)

5. **Sélectionner le type de zone** :
   - Optez pour une **zone de recherche inversée IPv4**, car nous travaillons avec des adresses IPv4

![Rev](https://github.com/user-attachments/assets/e8d15945-0351-4036-9f8d-715a644a86d6)

6. **Configurer l'ID réseau** :
- L'étape "Nom de la zone de recherche inversée" est importante, car elle contient le champ "ID réseau" où on doit déclarer le sous-réseau concerné par la zone de recherche inversée. 
- J'indique "`10.11.1.1`", car cette zone est associée au réseau "`10.11.1.0/24`". On peut voir que la zone sera nommée : `1.11.10.in-addr.arpa`.

![arpa](https://github.com/user-attachments/assets/e141231e-d318-4bb4-9ec0-c2c607d00119)

7. **Configurer les mises à jour dynamiques** :
   - Sélectionnez **Allow only secure dynamic updates** pour protéger la zone.

![dyna](https://github.com/user-attachments/assets/a18de845-28d6-4bb3-89e7-d9239b58059e)

8. **Finaliser la création** :
   - Cliquez sur **Finish**. La zone de recherche inversée apparaît immédiatement dans l'interface.

   ![termarp](https://github.com/user-attachments/assets/134ecd56-a111-49ce-a111-2b38d5284aa6)

   ![zonenslook](https://github.com/user-attachments/assets/0134cb94-b3e1-41ec-b278-447b3d800a02)

### Création d'un enregistrement PTR

1. **Ajouter un enregistrement PTR** :
   - Faites un clic droit sur la zone de recherche inversée et sélectionnez **New Pointer (PTR)**.

   ![ptr](https://github.com/user-attachments/assets/0d06a113-96cb-4827-9110-3db0d16ea98e)

2. **Configurer l’enregistrement PTR** :
   - Entrez l'adresse IP de l'hôte (par exemple : `10.11.1.10`) et son nom d'hôte complet (FQDN), comme `DC-SRV01.lab.local`.
   - Cliquez sur **OK** pour valider.

   ![image](https://github.com/user-attachments/assets/053d92c8-82ad-4744-abaa-c43ea4577b15)

3. **Vérifier l’enregistrement** :
   - L'enregistrement PTR est maintenant disponible. Il est statique et n'expirera pas.

4. **Test avec nslookup** :
   - Effectuez une requête `nslookup` pour vérifier que la résolution inversée fonctionne. Cette fois-ci, le serveur retourne le nom d'hôte correspondant à l'adresse IP.

   ![NSlookup](https://github.com/user-attachments/assets/34d6bd0d-2832-4e76-9174-6f86b6e32d96)

Pour gagner du temps lors de la configuration de multiples hôtes, vous pouvez utiliser la commande PowerShell suivante :

```powershell
Add-DnsServerResourceRecordPtr -ZoneName "1.11.10.in-addr.arpa" -Name "10" -PtrDomainName "DC-SRV01.lab.local" -TimeToLive 01:00:00
```

- **ZoneName** : nom de la zone de recherche inversée.
- **Name** : dernier octet de l'adresse IP (par exemple : `10` pour `10.11.1.10`).
- **PtrDomainName** : nom d'hôte complet (FQDN).
- **TimeToLive** : optionnel, spécifie la durée de mise en cache.







## Configuration des OU, des GPO, des utilisateurs et de l'Active Directory en général

Dans **Server Manager**, accédez à **Tools > Active Directory Users and Computers** pour ouvrir l'interface de gestion de l'Active Directory.

![ADU&C](https://github.com/user-attachments/assets/8795e63d-c2eb-4bfe-9ce2-2d4f722e68ff)

À la racine de notre domaine, vous trouverez des "conteneurs" existants tels que **builtin** ou **Users**. Ces conteneurs ne sont pas pratiques, car ils manquent de structure hiérarchique. Il est donc recommandé de créer des **Organizational Units (OU)** à la place.



### Création des OU

Nous allons créer trois OU pour organiser nos objets Active Directory :
- **Utilisateurs**
- **Groupes**
- **Ordinateurs**

1. Faites un clic droit sur votre domaine > **New > Organizational Unit**.
2. Entrez le nom de l’OU, puis validez.

   ![newou](https://github.com/user-attachments/assets/69de01a6-d2dd-4ae8-95cd-8a013d35a895)

   ![ou3](https://github.com/user-attachments/assets/d7022bff-2191-4c40-9b90-dcdda6804e30)


### Création des groupes

1. Dans l’OU **Groupes**, faites un clic droit > **New > Group**.
2. Créez un groupe nommé **Etudiants** (ou tout autre nom approprié).

   ![group](https://github.com/user-attachments/assets/abb4dc80-86a5-4791-bab9-a47d6f3b0e82)


### Création des utilisateurs

1. Accédez à l’OU **Utilisateurs**.
2. Faites un clic droit > **New > User**.
3. Remplissez les champs pour chaque utilisateur (un par élève, par exemple).
4. Spécifiez que les mots de passe :
   - Ne nécessitent pas de changement lors de la première connexion.
   - N’expirent jamais.

   ![user](https://github.com/user-attachments/assets/a5a9396b-dd5e-4986-8180-6542156300c0)

   ![mdpuser](https://github.com/user-attachments/assets/4597d226-821b-4345-badb-3c91af9631ef)


### Ajout des utilisateurs au groupe

1. Faites un clic droit sur le groupe **Etudiants** > **Properties** > onglet **Members**.

   ![pro](https://github.com/user-attachments/assets/e5cdfe06-e35c-4113-a2c8-ddceaf945059)

2. Cliquez sur **Add**, puis sur **Advanced** pour rechercher les utilisateurs.
3. Cliquez sur **Find Now**, sélectionnez les utilisateurs souhaités, puis ajoutez-les au groupe.

   ![addf](https://github.com/user-attachments/assets/ed32e3f2-cb69-43b0-889d-574c31f82249)

   ![studentadd](https://github.com/user-attachments/assets/7555992e-c334-4c7a-9315-34479b6d5acf)

4. Appliquez les modifications pour finaliser l’ajout.

### Configuration des GPO et Paramètres Spécifiques


#### Configurer les paramètres NTP (Serveur de temps)

##### Étapes :

1. **Ouvrir la console de gestion des GPO** :
   - Sur le serveur, ouvrez la console **Gestion des stratégies de groupe** (Group Policy Management Console - GPMC) en tapant `gpmc.msc` dans **Exécuter** (Win + R).

2. **Créer ou modifier une GPO** :
   - Créez une nouvelle GPO (ex. : "Paramètres_NTP") ou modifiez une GPO existante.

3. **Configurer les paramètres NTP** :
   - Naviguez dans :
     ```
     Configuration de l'ordinateur > Modèles d'administration > Système > Services de temps Windows > Fournisseur de temps Windows
     ```
   - Activez et configurez la stratégie **Configurer un client NTP Windows** :
     - **Mode NTP** : Activez cette stratégie.
     - **Serveur NTP** : Spécifiez un serveur NTP, par exemple `time.windows.com` ou votre serveur local.
   - Activez également la stratégie **Configurer les paramètres du service de temps Windows** :
     - Configurez une synchronisation automatique avec le serveur NTP.

4. **Appliquer la GPO** :
   - Associez cette GPO au domaine ou à l’unité organisationnelle (OU) appropriée.

#### Mettre en place une politique de complexité de mots de passe

##### Étapes :

1. **Configurer la politique de mot de passe** :
   - Créez une nouvelle GPO (ex. : "Politique_Mot_de_passe") ou modifiez une GPO existante.
   - Naviguez dans :
     ```
     Configuration de l'ordinateur > Paramètres Windows > Paramètres de sécurité > Stratégies de compte > Stratégie de mot de passe
     ```

2. **Modifier les paramètres** :
   - **Exiger des mots de passe complexes** : Activez cette option.
   - **Longueur minimale du mot de passe** : Configurez une longueur minimale de 8 caractères.
   - **Mémorisation des mots de passe** : Activez cette option pour empêcher la réutilisation des 5 derniers mots de passe.

3. **Appliquer la GPO** :
   - Associez cette GPO à l’unité organisationnelle (OU) cible ou au domaine.


#### Autoriser la connexion RDP pour le groupe "Étudiants"

##### Étapes :

1. **Ajouter le groupe "Étudiants" à l’accès Bureau à distance** :
   - Assurez-vous que le groupe **Étudiants** existe dans Active Directory.
   - Si le serveur n’est pas un contrôleur de domaine :
     - Ouvrez `lusrmgr.msc` (Gestion des utilisateurs locaux et groupes).
     - Ajoutez le groupe "Étudiants" au groupe local **Utilisateurs du Bureau à Distance**.
   - Si le serveur est un contrôleur de domaine :
     - Utilisez une GPO pour configurer l’autorisation RDP.

2. **Configurer via une GPO** :
   - Créez une nouvelle GPO (ex. : "Autorisation_RDP") ou modifiez une GPO existante.
   - Naviguez dans :
     ```
     Configuration de l'ordinateur > Paramètres Windows > Paramètres de sécurité > Stratégies locales > Attribution des droits utilisateur
     ```
   - Modifiez la stratégie **Autoriser l'ouverture d'une session via les services Bureau à Distance** :
     - Ajoutez le groupe "Étudiants".

3. **Configurer les paramètres de pare-feu** :
   - Toujours dans la GPO, allez dans :
     ```
     Configuration de l'ordinateur > Paramètres Windows > Paramètres de sécurité > Pare-feu Windows > Paramètres avancés > Règles entrantes
     ```
   - Activez ou créez une règle pour **Bureau à distance (TCP-In)** afin de permettre les connexions RDP.

4. **Appliquer la GPO** :
   - Associez cette GPO à l’OU contenant les ordinateurs concernés.


#### Associer une GPO à une OU

##### Étapes :

1. **Ouvrir la console de gestion des GPO** :
   - Connectez-vous au serveur avec un compte administrateur.
   - Lancez la console GPMC en tapant `gpmc.msc` dans **Exécuter** (Win + R).

2. **Naviguer vers l’OU cible** :
   - Développez l’arborescence :
     ```
     Forêt > Domaines > formation.lab > OU étudiant
     ```
   - Sélectionnez l’OU à laquelle vous souhaitez associer une GPO.

3. **Lier une GPO existante** :
   - Faites un clic droit sur l’OU cible.
   - Sélectionnez **Lier un objet de stratégie de groupe existant**.
   - Choisissez la GPO que vous souhaitez appliquer.

4. **Appliquer immédiatement** :
   - Exécutez `gpupdate /force` pour forcer l'application immédiate.

#### Résultats attendus

- **Synchronisation NTP** : Les ordinateurs du domaine se synchronisent automatiquement avec le serveur NTP.
- **Politique de mot de passe conforme** : Les mots de passe des utilisateurs répondent aux exigences de sécurité définies.
- **Accès RDP configuré** : Le groupe "Étudiants" peut se connecter via Bureau à Distance, et les connexions sont autorisées par le pare-feu.


## Configuration de la machine routeur Linux (VM0)

Pour permettre au DHCP de fonctionner entre les VLANs, il est nécessaire de rediriger les requêtes DHCP, car elles sont envoyées sous forme de broadcast et ne traversent pas les réseaux.

1. Installez le paquet **isc-dhcp-relay** :
   ```bash
   apt install isc-dhcp-relay
   ```

2. Lors de l'installation, spécifiez l’adresse du serveur DHCP (par exemple : **10.11.1.10**).

   ![dhcprelay](https://github.com/user-attachments/assets/d8e2ee09-d4a9-44d0-a8dd-eb2c804ae2ce)


## Configuration de la machine cliente

L’installation et la configuration matérielle de la machine cliente sont similaires à celles du Domain Controller.

1. Une fois arrivé sur le bureau, accédez à :
   - **Control Panel > System and Security > System > Advanced System Settings**.
2. Modifiez le nom de domaine pour intégrer la machine au domaine Active Directory, et renommez le PC si nécessaire.

   ![welcome](https://github.com/user-attachments/assets/dc79f45d-3884-4859-a92d-fbe4d22d5bbd)


### Vérifications de la connectivité

1. **Commande `ipconfig`** :
   - Vérifiez que la configuration réseau de la machine est correcte.
   - Exemple de résultat attendu :

     ![ipconfig](https://github.com/user-attachments/assets/07dea78e-e440-4cfd-bb4b-07613aae6ed4)

2. **Icône Ethernet** :
   - Si le DNS est bien configuré, l'icône Ethernet s’affiche en bas à droite de l’écran.

     ![ethernet](https://github.com/user-attachments/assets/7591ff10-2ea4-4ef9-b257-33c6176ab98a)

3. **Accès réseau** :
   - La machine cliente doit être visible sur le réseau.

     ![lol](https://github.com/user-attachments/assets/944f48f9-b41e-4511-ad92-7d254dc77de6)

     ![Capture d'écran 2024-11-17 161238](https://github.com/user-attachments/assets/a4e8e0bb-8da3-428f-84db-800022080b32)

4. **Accès à Internet** :
   - Vérifiez que la machine peut accéder à Internet (par exemple en effectuant un ping ou en ouvrant une page web).

     ![pingoogle](https://github.com/user-attachments/assets/23009692-7a93-4106-8159-9ae38f1cea69)

     ![ytb](https://github.com/user-attachments/assets/d2722eec-5605-4dc8-96f2-062136b5f094)


# Questions théoriques
1. **Que signifie l'acronyme "FSMO" dans le cadre de ce cours ? Expliquez brièvement le concept associé.**

L'acronyme "FSMO" signifie "Flexible Single Master Operation" (Opérations à Maître Unique Flexible). Dans un environnement Active Directory, bien que la plupart des opérations soient répliquées entre plusieurs contrôleurs de domaine, certaines tâches critiques nécessitent un contrôle unique pour éviter les conflits. Ces tâches sont attribuées à des rôles FSMO spécifiques, chacun étant détenu par un seul contrôleur de domaine à la fois. Il existe cinq rôles FSMO :

- **Maître de schéma** : responsable des modifications du schéma Active Directory.
- **Maître d'attribution des noms de domaine** : gère l'ajout ou la suppression de domaines dans la forêt.
- **Maître RID (Relative Identifier)** : attribue des pools de RID aux contrôleurs de domaine pour la création d'objets.
- **Émulateur PDC (Primary Domain Controller)** : assure la compatibilité avec les anciens systèmes et gère les réinitialisations de mots de passe.
- **Maître d'infrastructure** : maintient les références aux objets d'autres domaines.

Ces rôles garantissent le bon fonctionnement et la cohérence de l'Active Directory. 

2. **Qu'est-ce qu'une GPO ? À quoi ça sert ?**

Une **GPO** (Group Policy Object) est un ensemble de règles définies dans Active Directory pour gérer et configurer de manière centralisée les paramètres des systèmes et des utilisateurs au sein d'un domaine. Les GPO permettent aux administrateurs de contrôler divers aspects, tels que les configurations système, les paramètres de sécurité, l'installation de logiciels et les scripts de démarrage ou d'arrêt. En appliquant des GPO, il est possible d'assurer une uniformité des configurations et de renforcer la sécurité sur l'ensemble des machines et des comptes utilisateurs du domaine. 

3. **Dans les groupes d'utilisateurs, quelle est la différence entre un Security Group et un Distribution Group ? Quels sont les scopes possibles d'un Security Group et à quoi correspond chaque scope ?**

- **Security Group** : utilisé pour attribuer des permissions et des droits d'accès aux ressources du réseau. Les membres d'un Security Group peuvent se voir accorder ou refuser l'accès à des ressources spécifiques, telles que des fichiers, des dossiers ou des imprimantes.

- **Distribution Group** : utilisé principalement pour la distribution d'e-mails. Il sert à envoyer des messages à un ensemble d'utilisateurs, mais ne peut pas être utilisé pour attribuer des permissions sur des ressources.

Les scopes (portées) possibles d'un Security Group sont :

- **Global** : peut contenir des utilisateurs, des groupes et des ordinateurs du même domaine et être utilisé pour accorder des permissions dans n'importe quel domaine de la forêt.

- **Domain Local** : peut contenir des utilisateurs, des groupes et des ordinateurs de n'importe quel domaine, mais ne peut accorder des permissions que sur des ressources du domaine où le groupe est créé.

- **Universal** : peut contenir des utilisateurs, des groupes et des ordinateurs de n'importe quel domaine de la forêt et accorder des permissions sur des ressources dans n'importe quel domaine.

Le choix du scope dépend de la structure de l'organisation et des besoins en matière de gestion des permissions et des ressources. 

# Problèmes

Cette section regroupe tous les problèmes rencontrés au cours de la réalisation de ce TP, ainsi que les solutions apportées.

### Affichage SPICE

Dans ce laboratoire, il est nécessaire d’utiliser **SPICE Display** pour déverrouiller Windows avec la combinaison **CTRL+ALT+DEL**. Cependant, un problème récurrent survient rapidement : la souris est extrêmement décalée par rapport à l’affichage de Windows, rendant son utilisation très pénible. Parfois, il semble même que les curseurs "s’évitent".

#### Solution

1. Accédez à **VM > Options** et modifiez l’option **Use tablet for pointer** :
   - Désactivez puis réactivez cette option.
   - Cela permet de résoudre le problème. La souris peut avoir une légère latence, mais suit correctement le curseur.
   ![tablet](https://github.com/user-attachments/assets/5bc85948-a05f-4338-aff7-7914f8603bb6)

2. Nous avons également essayé des alternatives, comme redimensionner la fenêtre de la console SPICE, mais cela n’a pas donné de résultats satisfaisants.
   ![resize](https://github.com/user-attachments/assets/21d0dad9-10f9-4d32-ba95-c2c47ad6331b)


### Drivers Virtio

Lors de notre première connexion à **Windows Server**, nous avons rencontré une erreur critique :

![virtierr](https://github.com/user-attachments/assets/731a4a21-4f11-43dc-8d7d-e9816a812cf0)

#### Problème
Aucune interface Ethernet n’était disponible, empêchant toute connectivité réseau.

#### Solution
- Le problème était dû à l’absence des **drivers Virtio** nécessaires pour reconnaître le matériel virtuel.
- Une fois les **Drivers Virtio** installés via l’ISO fourni, l’interface Ethernet est apparue et le problème a été résolu.

# Sources & Références

1. [Documentation Active Directory de M. Batugowski](#)
2. [Tutoriel VLAN et sous-réseaux](#)
3. [Labo 3 - Active Directory (Moodle)](https://moodle.ephec.be/pluginfile.php/801939/mod_resource/content/0/Labo3-Active%20Directory.pdf)

## Active Directory
4. [Tutoriel - How to Install Active Directory on Windows Server 2022 (EaseUS)](https://www.easeus.com/todo-backup-guide/how-to-install-active-directory-on-windows-server-2022.html)
5. [Configurer un contrôleur de domaine avec Windows Server 2022 (Vemotech)](https://www.vemotech.fr/tutorials/configurer-un-controlleur-de-domaine-avec-windows-server-2022-668999)
6. [Tutoriel - How to Install Active Directory on Windows Server 2022 (EaseUS)](https://www.easeus.com/todo-backup-guide/how-to-install-active-directory-on-windows-server-2022.html)

## DHCP
7. [Configurer un serveur DHCP sous Windows Server 2022 (RDR-IT)](https://rdr-it.com/serveur-dhcp-installer-configurer-windows-serveur-2022/)

## Drivers et réseau
8. [Problème : Windows could not find a driver for your network (Microsoft Answers)](https://answers.microsoft.com/en-us/windows/forum/all/windows-could-not-find-a-driver-for-your-network/09eea831-7f6a-48f7-8c92-6a607cd85134)

## Proxmox
9. [Déplacer le disque dur d’une VM vers un autre stockage (Memo Linux)](https://memo-linux.com/proxmox-deplacer-le-disque-dur-dune-vm-vers-un-stockage-differents/)

## Windows Server 2022 Installation
10. [Installation pas à pas de Windows Server 2022 (ToutWindows)](https://www.toutwindows.com/windows-serveur-2022-installation-pas-a-pas/)

## Gestion des utilisateurs et groupes
11. [Créer un utilisateur de domaine et gérer les groupes (Tutos Info)](https://tutos-info.fr/wp-content/uploads/2022/07/TUTORIEL-CREER-UN-UTLISATEUR-DU-DOMAINE-ET-GERER-LES-GROUPES.pdf)
12. [Tutoriel vidéo : Configurer un Active Directory sous Windows Server 2022 (YouTube)](https://youtu.be/mhdcgKw_v5A?si=brm7oPBkXBdVNCua)

## DNS
13. [Guide - DNS sous Windows Server 2022 : Configurer une zone de recherche inversée (IT Connect)](https://www.it-connect.fr/dns-sous-windows-server-2022-comment-configurer-une-zone-de-recherche-inversee/)

## Partage de fichiers
14. [Configurer un dossier partagé et gérer les permissions sous Windows Server 2022 (Medium)](https://medium.com/@2004.vimald/setup-share-folder-and-permission-in-windows-server-2022-a5215060dcb7)




 