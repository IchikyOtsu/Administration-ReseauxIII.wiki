# Introduction

*Proxmox Virtual Environment (VE)* est un hyperviseur de type "bare metal", reposant sur la technologie KVM, avec une interface graphique basée sur Debian. Cela signifie que les logiques réseau utilisées dans Proxmox sont très proches de celles de Debian. 

L'objectif de ce laboratoire est de construire une infrastructure virtuelle complète sur une série d'hyperviseurs partagés entre plusieurs groupes dans le cadre des cours d'administration des réseaux et de sécurité des réseaux pratiques.

Les serveurs sont mis à disposition en mode **best effort**, ce qui signifie que le service est fourni sans aucune garantie formelle de disponibilité ou de performance. Contrairement à un **Service Level Agreement (SLA)** qui imposerait des exigences contractuelles, cette infrastructure peut subir des interruptions ou des variations de performances sans répercussions directes pour l'institution.

# Procédure de configuration

### Compréhension de l'infrastructure

L'EPHEC met à disposition un ensemble de quatre hyperviseurs physiques : **hyp-1**, **hyp-2**, **hyp-3**, et **hyp-4**. Chaque groupe travaille sur un hyperviseur spécifique, notre groupe ayant accès à une VM dans le nœud **hyp-1**. 

Notre tâche consiste à configurer une machine virtuelle dédiée appelée **hyp-stu-111**, qui sert d’hyperviseur étudiant. Cela nous permet de déployer et de gérer nos propres machines virtuelles à l’intérieur de cet hyperviseur étudiant.

![Screen1](https://github.com/user-attachments/assets/949471df-f465-42dc-84d2-db2ee7d26685)

_Figure 1: Architecture des hyperviseurs utilisés dans ce laboratoire._

### Connexion à notre machine virtuelle

Pour accéder à l'hyperviseur principal, nous devons nous connecter via l'une des URL suivantes, correspondant à l’hyperviseur utilisé par notre groupe :
- https://hyp-01.lssystem.be
- https://hyp-02.lssystem.be
- https://hyp-03.lssystem.be
- https://hyp-04.lssystem.be

En utilisant les identifiants fournis (**stuGID**, par exemple **stu11**) et le mot de passe initial (**Test1234**), nous pouvons accéder à notre machine virtuelle **hyp-stu-111**.

![screen2](https://github.com/user-attachments/assets/5710fc73-6513-45bb-b8a0-786c605f0ed1)
_Figure 2: Interface de connexion à l’hyperviseur Proxmox._

#### Authentification

Lors de la connexion, il est crucial de sélectionner le **Proxmox VE Authentication Server** et non **Linux PAM standard authentication**, car nous utilisons l'authentification interne de Proxmox. 

![Capture d'écran 2024-10-18 004305](https://github.com/user-attachments/assets/f51d8731-ccf2-4f77-91a1-1071e1b9db50)

_Figure 3: Sélection du type d’authentification._

Il s'agit de la méthode d'authentification, en résumé **Proxmox VE Authentication Server** est un système d'authentification interne à Proxmox. Les utilisateurs sont directement gérés et stockés dans la base de données de Proxmox VE. 

Tandis que, **Linux PAM Standard Authentication** (*Pluggable Authentication Modules*) est un mécanisme d'authentification standard utilisé dans la plupart des distributions Linux. Il permet à Proxmox d'utiliser le système d'authentification des comptes Linux sous-jacents.

Une fois connecté, nous devons immédiatement changer le mot de passe pour garantir la sécurité de l'hyperviseur. Cela se fait en cliquant sur l'icône utilisateur en haut à droite, puis en choisissant "Password".

![Capture d'écran 2024-10-18 005047](https://github.com/user-attachments/assets/e0bfc796-66c5-4e85-ab98-98d3dab70dbb)

_Figure 4: Changement du mot de passe initial pour améliorer la sécurité._

### Installation de Proxmox sur hyp-stu-111

Après avoir modifié le mot de passe, nous procédons à l'installation de Proxmox sur notre machine virtuelle.

1. **Lancement de l'installation via l'onglet Console** : L’installation graphique (GUI) est choisie pour simplifier la configuration des interfaces réseau par la suite.

   <img width="400" alt="install-proxmox-start-screen" src="https://github.com/user-attachments/assets/12d6a90d-1531-4618-b3e8-07b945e48b40">

2. **Acceptation de la licence (EULA)**.

   <img width="400" alt="agree-to-the-eula" src="https://github.com/user-attachments/assets/ce28eac7-6bf3-466e-8437-50468676c55d">

3. **Sélection du disque de **8 Go** pour l’installation**.

   <img width="400" alt="select-hard-disk" src="https://github.com/user-attachments/assets/39a942dd-83b0-4639-a4a5-509831e6dd8c">


4. **Configuration de la localisation et du fuseau horaire** pour assurer la cohérence des logs et des tâches planifiées.

   <img width="400" alt="select-location-and-time-zone" src="https://github.com/user-attachments/assets/4cb23a46-dcef-4391-b8cb-7a0dc08f656c">

5. **Définition d’un mot de passe root sécurisé** pour renforcer la sécurité.

   <img width="400" alt="choose-root-password" src="https://github.com/user-attachments/assets/06897bd3-8182-420e-9feb-98e5a9466a2b">

6. **Configuration réseau** : L’adresse IP utilisée pour notre hyperviseur est **172.16.0.11/24**, avec **172.16.0.1** comme passerelle et **1.1.1.1** comme DNS. Le nom de domaine complet (FQDN) est défini comme **hyp-stu-111.ephec.lab**.

   <img width="400" alt="proxmox-network-configuration" src="https://github.com/user-attachments/assets/43c3104a-292d-4111-a441-13b91ca5ea53">

Après un récapitulatif des paramètres, l'installation est lancée. Un redémarrage de la machine est ensuite nécessaire pour finaliser l'installation.

### Connexion au jump

Une fois l’installation terminée, Proxmox fournit une adresse IP pour accéder à la configuration via un navigateur. Toutefois, l'accès direct à ce réseau depuis l'extérieur n'est pas possible dans notre contexte. Nous devons donc utiliser un **jump** dans le réseau EPHEC pour nous connecter.

Par la suite nous allons devoir définir un VPN privé pour accéder à notre réseau via l'extérieur.

Sur Windows, cela se fait via le **Remote Desktop Protocol (RDP)**, un protocole permettant de se connecter à un serveur ou un bureau à distance.

![Capture d'écran 2024-10-18 011158](https://github.com/user-attachments/assets/6bfb0211-c167-4522-a556-fd620de35d51)

_Figure 5: RDP sur window._

L’adresse IP du jump pour l'hyperviseur 1 est la suivante : **193.190.65.82:33891**. 

![Capture d'écran 2024-10-18 011225](https://github.com/user-attachments/assets/f8747bf6-bd90-4270-8327-c79e53d14b58)

_Figure 6: Connection au jump via RDP_

Vous pouvez apercevoir une fenêtre qui nous demande un login et un mot de passe qui est normalement stuGID et le mot de passe modifié au tout début du laboratoire. **Si jamais cela ne fonctionne pas, essayez le mot de passe par défaut Test1234.** 

![Capture d'écran 2024-10-17 160834](https://github.com/user-attachments/assets/7ea34e9f-f964-45f8-ad12-48e4e073117c)

_Figure 7: Page de connexion au jump_

Une fois connecté, nous ouvrons un navigateur sur le Jump et nous saisissons l'IP qui à été donné à la fin de l'installation de ProxMox sur l'hyp-stu-111 dans ce dernier afin d’accéder à l’authentification. 

![Capture d'écran 2024-10-18 080217](https://github.com/user-attachments/assets/bae67f37-7d68-4623-9aaf-53b80d139ab9)

_Figure 8: Authentification à l'hyperviseur student_

Nous utilisons cette fois l’authentification **Linux PAM** pour accéder à l’hyperviseur, car il s’agit d’une authentification liée à l’installation du système Debian. Nous utiliserons le login et le mot de passe définis lors de l'installation de ProxMox. C'est à dire root et le mot de passe définit. Une fois fait nous arrivons sur une page de configuration.

![image](https://github.com/user-attachments/assets/654f0931-2dc0-479c-af6f-99765e1cf431)

_Figure 9: Page de configuration Proxmox hyp-stu-111_

### Configuration de hyp-stu-111

Dans l’interface Proxmox, on sélectionne le *node* hyp-stu-111 et on va dans l'onglet **System>Network**. La on crée deux Linux Bridges en 

1. **Création de deux Linux Bridges** dans l’onglet Network, en laissant les paramètres par défaut.
2. **Création d’un volume ZFS** en miroir (RAID 1) pour les VMs, nommé **VMs**.
3. **Téléchargement de l’image Debian net install** pour installer sur nos VMs, cette version légère étant adaptée au stockage limité disponible.

Nous créons ensuite trois machines virtuelles :
- La première connectée à **vmbr1**.
- La deuxième connectée à **vmbr2**.
- La troisième connectée à **vmbr1** et **vmbr2** pour servir de routeur.

L’objectif est d’assurer la communication entre VM1 et VM2 via le routeur VM3, et éventuellement d’assurer une connexion à Internet via **vmbr0**.

### Création de la VM0

#### Étapes pour créer la VM0 sous Debian :

1. **Créer une nouvelle VM**
   - Dans l'interface de gestion, cliquez sur l'option `Créer une VM`.

![image](https://github.com/user-attachments/assets/38c0263d-2fb5-4f8d-9c05-d5285ad8da1c)

2. **Définir le nom de la VM**
   - Renseignez le nom de la VM : `VM0`.

![image](https://github.com/user-attachments/assets/1ce6c698-93ef-4890-b070-b763ae2a7c75)

3. **Choisir l'ISO**
   - Sélectionnez l'ISO à utiliser, ici : `Debian`.

![image](https://github.com/user-attachments/assets/1cd421a1-7ac4-4ccf-b6d8-916b5cc5c2da)


4. **Configurer la taille du disque**
   - Ajustez la taille du disque à `4 Go`.

![image](https://github.com/user-attachments/assets/4691ff2d-883f-4c14-9108-78da6d5600fc)


5. **Assigner le(s) bridge(s) réseau**
   - Associez les bridge(s) réseau nécessaire(s) à la VM.

![image](https://github.com/user-attachments/assets/5b829123-d367-464a-b0ae-e0b6bf2e9f60)

Créons VM1 et VM2 de la même manière, en veillant à bien assigner les bridges réseau qui leur sont associés.

Voici la procédure reformulée pour un wiki GitHub, avec une meilleure structure et clarté :


### Démarrer et configurer la machine virtuelle

#### Étapes d'installation de Debian via l'interface graphique :

1. **Démarrer la machine virtuelle**
   - Sélectionnez l'option `Installation graphique`.

![image](https://github.com/user-attachments/assets/094c9b11-2a8e-4d37-af66-a0689dce2f6d)


2. **Choisir les paramètres régionaux**
   - Sélectionnez la langue et le pays appropriés pour votre installation.

![image](https://github.com/user-attachments/assets/c84093fa-3cb6-4d58-8b1c-26a1f841f878)
![image](https://github.com/user-attachments/assets/d7b25c8e-821a-4fa0-96fe-ca15848d5cf7)


3. **Configurer le clavier**
   - Choisissez la configuration de clavier souhaitée.

![image](https://github.com/user-attachments/assets/071a859b-7657-4b45-a6b9-6762211a19be)


4. **Tentative de configuration DHCP**
   - La tentative de configuration DHCP échoue (car aucun serveur DHCP n'est disponible).

![image](https://github.com/user-attachments/assets/dd1f64ba-bc11-41e5-90af-6857963f02c9)


5. **Configurer le réseau manuellement**
   - Sélectionnez l'option pour configurer le réseau manuellement.

![image](https://github.com/user-attachments/assets/231345f3-7518-4994-8f36-fe0c44039b16)


6. **Configurer l'adresse IP et le masque de sous-réseau**
   - Entrez l'adresse IP de la machine ainsi que son masque de sous-réseau.

![image](https://github.com/user-attachments/assets/48387baf-ca50-4e0f-8bff-24ed8f507e17)
![image](https://github.com/user-attachments/assets/6c54a197-baad-4327-b5cd-ff969a614715)


7. **Définir la passerelle par défaut**
   - Indiquez la passerelle par défaut pour la machine.

![image](https://github.com/user-attachments/assets/52fdc99b-8033-495c-b059-824d235494d9)


8. **Configurer le serveur DNS**
   - Utilisez le serveur DNS de Google : `8.8.8.8`, si aucun autre serveur n'est disponible.

![image](https://github.com/user-attachments/assets/140f06e9-bdd9-4285-a76c-610902aac780)


9. **Définir le nom de la machine, le domaine (formation.lab) et le mot de passe système**
   - Saisissez le nom de la machine, le domaine et un mot de passe pour le système.

![image](https://github.com/user-attachments/assets/21c4281a-06b4-47d9-8141-34c3dbf0e06b)
![image](https://github.com/user-attachments/assets/c76cdc03-eb18-47c2-857e-b237a07fe1c2)



10. **Créer un utilisateur**
    - Indiquez un nom d'utilisateur et définissez son mot de passe.

![image](https://github.com/user-attachments/assets/83cb7e57-7e97-4e73-99e3-210c148fe7ff)
![image](https://github.com/user-attachments/assets/cced95fb-6a3b-461b-a59f-5aafe58eabb0)



11. **Partitionner le disque**
    - Choisissez d'utiliser l'intégralité du disque.
    - Sélectionnez l'option `Tout dans une seule partition`.

![image](https://github.com/user-attachments/assets/21c66124-802b-4619-8a13-6a2e7659d9ab)
![image](https://github.com/user-attachments/assets/e47ff2bc-e2f6-4a1f-bb4f-4278182ac2fa)




12. **Finaliser l'installation**
    - Cliquez sur `Terminer`.
    - Validez en cliquant sur `Oui` pour confirmer la configuration du disque.

![image](https://github.com/user-attachments/assets/dd58747f-5ba5-4349-845e-deb41a4713a4)
![image](https://github.com/user-attachments/assets/68997b2b-2c3b-4388-98e5-deacb5f677e2)


13. **Configurer l'outils de gestion des paquets**
    - Sélectionnez `non` afin de pouvoir continuer, nous n'avons pas d'autres support d'installation.
    - Configurez le miroir de l'archive Debian et sélectionner celui le plus proche de vous.
    - Nous n'avons pas de mandataire HTTP à ce stade, nous allons en avoir besoin plus tard.

![image](https://github.com/user-attachments/assets/f6880416-6f63-4075-9e42-157046685750)
![image](https://github.com/user-attachments/assets/37ec5695-7a34-47de-816a-2d4a1e5f35ef)
![image](https://github.com/user-attachments/assets/431159b7-3b58-43b8-8c52-8e1dc3471c78)
![image](https://github.com/user-attachments/assets/a80cc065-5bf8-429c-ac08-a42a2f87c82b)


14. **Popularity-contest**
    - Cette étape est facultative, cela concerne la collecte de données afin de nous les monitorer.
    - Modifiable à tout moment

![image](https://github.com/user-attachments/assets/e7e2b243-ddaa-45d4-9464-040d84bc9383)


14. **Sélection des logiciels**
    - Il faut désormais installer les ensembles logiciel nécessaires à nos besoins.
    - Vous pouvez installer plus de dépendances que celles qui sont proposer par défaut.

![image](https://github.com/user-attachments/assets/03c7396a-021b-4664-a0d0-835d66c763fd)


15. **Programme de démarrage GRUB**
    - GRUB permet de booter l'OS, il est indispensable à l'installation.

![image](https://github.com/user-attachments/assets/7d433126-95bd-4810-8442-d3652fcc1de9)
![image](https://github.com/user-attachments/assets/53694b84-9720-4d40-a701-019ffe3a9221)
![image](https://github.com/user-attachments/assets/6c9a250f-c650-4649-a059-8cce74349d65)




# Problèmes rencontrés

1. **Problème de connexion RDP** : À un moment, la connexion RDP n’était pas fonctionnelle en raison d’un problème général avec le **jump**, qui a rapidement été résolu par les administrateurs réseau.

![image](https://github.com/user-attachments/assets/285d3145-bd87-49f0-937a-0feca01535ea)

_Erreur de connexion RDP._

2. **Visibilité des VMs sur hyp-1** : Nous avons également rencontré un problème où nos hyperviseurs étudiants n’étaient plus visibles sur **hyp-1**, bien qu’ils soient toujours fonctionnels. Cela n'a pas affecté la progression du laboratoire car la configuration avait déjà été effectuée.

# Tests de communication

(Titres pour les étapes suivantes)

# Conclusion

# Références

- [Documentation officielle Proxmox](https://www.proxmox.com/en/proxmox-ve)
- [Guide d'administration réseau Debian](https://wiki.debian.org/NetworkConfiguration)
- [Tutoriel sur ZFS](https://openzfs.org/wiki/Main_Page)
- [Qu'est ce qu'un hyperviseur et les types d'hyperviseurs](https://www.purestorage.com/fr/knowledge/what-is-a-bare-metal-hypervisor.html)
- [SLA](https://wiki.debian.org/NetworkConfiguration)
- [PAM vs PVE](https://www.reddit.com/r/Proxmox/comments/kw1nef/eli5_pam_vs_pve_authentication_server/)
- [ProxMox installation step by step](https://phoenixnap.com/kb/install-proxmox)