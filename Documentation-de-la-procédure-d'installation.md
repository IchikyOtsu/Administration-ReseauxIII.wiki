```markdown
# Introduction

*Proxmox Virtual Environment (VE)* est un hyperviseur de type "bare metal", reposant sur la technologie KVM, avec une interface graphique basée sur Debian. Cela signifie que les logiques réseau utilisées dans Proxmox sont très proches de celles de Debian. 

L'objectif de ce laboratoire est de construire une infrastructure virtuelle complète sur une série d'hyperviseurs partagés entre plusieurs groupes dans le cadre des cours d'administration des réseaux et de sécurité des réseaux pratiques.

Les serveurs sont mis à disposition en mode **best effort**, ce qui signifie que le service est fourni sans aucune garantie formelle de disponibilité ou de performance. Contrairement à un **Service Level Agreement (SLA)** qui imposerait des exigences contractuelles, cette infrastructure peut subir des interruptions ou des variations de performances sans répercussions directes pour l'institution.

# Procédure de configuration

## Compréhension de l'infrastructure

L'EPHEC met à disposition un ensemble de quatre hyperviseurs physiques : **hyp-1**, **hyp-2**, **hyp-3**, et **hyp-4**. Chaque groupe travaille sur un hyperviseur spécifique, notre groupe ayant accès à une VM dans le nœud **hyp-1**. 

Notre tâche consiste à configurer une machine virtuelle dédiée appelée **hyp-stu-111**, qui sert d’hyperviseur étudiant. Cela nous permet de déployer et de gérer nos propres machines virtuelles à l’intérieur de cet hyperviseur étudiant.

![Screen1](https://github.com/user-attachments/assets/949471df-f465-42dc-84d2-db2ee7d26685)

_Figure 1: Architecture des hyperviseurs utilisés dans ce laboratoire._

## Connexion à notre machine virtuelle

Pour accéder à l'hyperviseur principal, nous devons nous connecter via l'une des URL suivantes, correspondant à l’hyperviseur utilisé par notre groupe :
- https://hyp-01.lssystem.be
- https://hyp-02.lssystem.be
- https://hyp-03.lssystem.be
- https://hyp-04.lssystem.be

En utilisant les identifiants fournis (**stuGID**, par exemple **stu11**) et le mot de passe initial (**Test1234**), nous pouvons accéder à notre machine virtuelle **hyp-stu-111**.

![screen2](https://github.com/user-attachments/assets/5710fc73-6513-45bb-b8a0-786c605f0ed1)

_Figure 2: Interface de connexion à l’hyperviseur Proxmox._

### Authentification

Lors de la connexion, il est crucial de sélectionner le **Proxmox VE Authentication Server** et non **Linux PAM standard authentication**, car nous utilisons l'authentification interne de Proxmox. 

![Capture d'écran 2024-10-18 004305](https://github.com/user-attachments/assets/f51d8731-ccf2-4f77-91a1-1071e1b9db50)

_Figure 3: Sélection du type d’authentification._

Le **Proxmox VE Authentication Server** est un système d'authentification interne à Proxmox, où les utilisateurs sont directement gérés et stockés dans la base de données de Proxmox VE. 

**Linux PAM Standard Authentication** est un mécanisme d'authentification standard utilisé dans la plupart des distributions Linux, permettant à Proxmox d'utiliser le système d'authentification des comptes Linux sous-jacents.

Une fois connecté, il est important de changer le mot de passe initial pour renforcer la sécurité de l'hyperviseur. Cela peut être fait en cliquant sur l'icône utilisateur en haut à droite, puis en sélectionnant "Password".

![Capture d'écran 2024-10-18 005047](https://github.com/user-attachments/assets/e0bfc796-66c5-4e85-ab98-98d3dab70dbb)

_Figure 4: Changement du mot de passe initial._

## Installation de Proxmox sur hyp-stu-111

Après avoir modifié le mot de passe, l'installation de Proxmox sur la machine virtuelle est la prochaine étape.

1. **Lancement de l'installation via l'onglet Console** : L’installation graphique (GUI) est choisie pour simplifier la configuration des interfaces réseau par la suite.

   <img width="400" alt="install-proxmox-start-screen" src="https://github.com/user-attachments/assets/12d6a90d-1531-4618-b3e8-07b945e48b40">

2. **Acceptation de la licence (EULA)**.

   <img width="400" alt="agree-to-the-eula" src="https://github.com/user-attachments/assets/ce28eac7-6bf3-466e-8437-50468676c55d">

3. **Sélection du disque de **8 Go** pour l’installation**.

   <img width="400" alt="select-hard-disk" src="https://github.com/user-attachments/assets/39a942dd-83b0-4639-a4a5-509831e6dd8c">

4. **Configuration de la localisation et du fuseau horaire** pour assurer la cohérence des logs et des tâches planifiées.

   <img width="400" alt="select-location-and-time-zone" src="https://github.com/user-attachments/assets/4cb23a46-dcef-4391-b8cb-7a0dc08f656c">

5. **Définition d’un mot de passe root sécurisé**.

   <img width="400" alt="choose-root-password" src="https://github.com/user-attachments/assets/06897bd3-8182-420e-9feb-98e5a9466a2b">

6. **Configuration réseau** : L’adresse IP utilisée pour notre hyperviseur est **172.16.0.11/24**, avec **172.16.0.1** comme passerelle et **1.1.1.1** comme DNS. Le nom de domaine complet (FQDN) est défini comme **hyp-stu-111.ephec.lab**.

   <img width="400" alt="proxmox-network-configuration" src="https://github.com/user-attachments/assets/43c3104a-292d-4111-a441-13b91ca5ea53">

Après un récapitulatif des paramètres, l'installation est lancée et un redémarrage est nécessaire pour la finaliser.

## Connexion au jump

Une fois l’installation terminée, Proxmox fournit une adresse IP pour la configuration via un navigateur. Cependant, l'accès direct à ce réseau depuis l'extérieur n'est pas possible. Nous utilisons donc un **jump** dans le réseau EPHEC pour nous connecter.

Sur Windows, cela se fait via **Remote Desktop Protocol (RDP)**.

![Capture d'écran 2024-10-18 011158](https://github.com/user-attachments/assets/6bfb0211-c167-4522-a556-fd620de35d51)

_Figure 5: RDP sur Windows._

L’adresse IP du jump pour l'hyperviseur 1 est **193.190.65.82:33891**.

![Capture d'écran 2024-10-18 011225](https://github.com/user-attachments/assets/f8747bf6-bd90-4270-8327-c79e53d14b58)

_Figure 6: Connexion au jump via RDP._

Saisissez le login et mot de passe : **stuGID** et le mot de passe modifié.

![Capture d'écran 2024-10-17 160834](https://github.com/user-attachments/assets/7ea34e9f-f964-45f8-ad12-48e4e073117c)

_Figure 7: Page de connexion au jump._

Ensuite, dans le navigateur du jump, saisissez l'IP donnée à la fin de l'installation de Proxmox pour accéder à l’authentification. Cette fois, nous utilisons **Linux PAM** pour nous connecter, avec les identifiants définis lors de l'installation.

![Capture d'écran 2024-10-18 080217](https://github.com/user-attachments/assets/bae67f37-7d68-4623-9aaf-53b80d139ab9)

_Figure 8: Authentification à l'hyperviseur étudiant._

Une fois connectés, nous arrivons sur une page de configuration.

![image](https://github.com/user-attachments/assets/654f0931-2dc0-479c-af6f-99765e1cf431)

_Figure 9: Page de configuration Proxmox hyp-stu-111._

## Configuration de hyp-stu-111

Dans l’interface Proxmox, sélectionnez le *node* hyp-stu-111 et allez dans **System>Network**. Créez deux Linux Bridges avec les paramètres par défaut.

![image](https://github.com/user-attachments/assets/761b202a-5a1b-430b-b80c-dab607e838ab)

Ensuite, appuyez sur "appliquer la configuration".

Dans **Disques>ZFS**, créez un volume ZFS avec les deux disques disponibles et nommez-le VMs. Ce volume servira de stockage pour les différentes VMs.

![image](https://github.com/user-attachments/assets/ce48eb13-c9de-4a04-a7d7-ba282924c3ed)

Ensuite, allez dans **Stockage>local>Images ISO** et téléchargez l'image du système d'exploitation.

![image](https://github.com/user-attachments/assets/6673c912-5302-47b2-833f-665683a2f358)

## Machines Virtuelles

Nous allons créer trois machines virtuelles :
- VM1 connectée à **vmbr1**
- VM2 connectée à **vmbr2**
- VM0, routeur, connectée à **vmbr1**, **vmbr2**, et **vmbr0** (Internet).

Voici le schéma réseau :

![image](https://github.com/user-attachments/assets/b945a92e-2b31-4e02-b790-ad5dc23b4a35)

### Création des VMs

Les étapes pour créer une VM sur Proxmox :
1. **Définir le nom de la VM** (VM0, VM1, ou VM2).
   ![image](https://github.com/user-attachments/assets/1ce6c698-93ef-4890-b070-b763ae2a7c75)
   
2. **Choisir l'ISO** (Debian).
   ![image](https://github.com/user-attachments/assets/1cd421a1-7ac4-4ccf-b6d8-916b5cc5c2da)

3. **Configurer la taille du disque** (4 Go).
   ![image](https://github.com/user-attachments/assets/4691ff2d-883f-4c14-9108-78da6d5600fc)

4. **Assigner le(s) bridge(s) réseau**.
   ![image](https://github.com/user-attachments/assets/5b829123-d367-464a-b0ae-e0b6bf2e9f60)

Une fois les VMs créées, VM0 doit recevoir deux interfaces réseau supplémentaires, associées aux bridges vmbr1 et vmbr2.

![image](https://github.com/user-attachments/assets/55bcdfc5-7486-4e88-92cd-3ad5471d2aa9)

---

## Démarrer et configurer les machines virtuelles

Nous allons démarrer les machines virtuelles et les configurer, en commençant par VM0, qui aura une installation légèrement différente des autres en raison de ses trois interfaces réseau. Voici l'installation de la VM0.

### Étapes d'installation de Debian via l'interface graphique :

1. **Démarrer la machine virtuelle**
   Sélectionnez l'option Installation graphique.
   ![image](https://github.com/user-attachments/assets/094c9b11-2a8e-4d37-af66-a0689dce2f6d)

2. **Choisir les paramètres régionaux**
   Sélectionnez la langue et le pays (France, Belgique), puis définissez le fuseau horaire. 
   ![image](https://github.com/user-attachments/assets/c84093fa-3cb6-4d58-8b1c-26a1f841f878)

3. **Configurer le clavier**
   Sélectionnez le clavier (AZERTY belge).
   ![image](https://github.com/user-attachments/assets/071a859b-7657-4b45-a6b9-6762211a19be)

4. Étape spécifique à VM0 : **Choix de l'interface réseau.**
   Sélectionnez l'interface principale ens18 (bridge 0).
   ![image](https://github.com/user-attachments/assets/fa25ac6a-04c6-490e-8dd1-c8b45761e6fc)

5. **Tentative de configuration DHCP**
   La configuration DHCP échoue, configurez donc le réseau manuellement.
   ![image](https://github.com/user-attachments/assets/dd1f64ba-bc11-41e5-90af-6857963f02c9)

6. **Configurer l'adresse IP et le masque de sous-réseau**
   - VM0 : 172.16.0.1/24
   - VM1 : 192.168.1.10/24
   - VM2 : 192.168.2.10/24
   ![image](https://github.com/user-attachments/assets/4eb9aa30-3795-4ee5-8762-3f533af7aad2)
   ![image](https://github.com/user-attachments/assets/c030f10c-3052-4bb5-9ec4-8a3252772153)

7. **Définir la passerelle**
   - VM0 : 172.16.0.1
   - VM1/2 : 192.168.1.1 et 192.168.2.1
   ![image](https://github.com/user-attachments/assets/b0926fff-fff4-4d7e-9a29-d7698188f391)

8. **Configurer le DNS**
   Utilisez 8.8.8.8 comme serveur DNS.
   ![image](https://github.com/user-attachments/assets/140f06e9-bdd9-4285-a76c-610902aac780)

9. **Définir le nom de la machine et le mot de passe root**
   ![image](https://github.com/user-attachments/assets/5f4f44a1-4f03-4a8f-a544-cb979c38f38a)

10. **Créer un utilisateur**
   Créez un utilisateur standard pour les tâches quotidiennes.
   ![image](https://github.com/user-attachments/assets/59564e0f-b6df-453a-a63d-004692fff4e3)

11. **Partitionner le disque**
   Utilisez l'option d'utilisation complète du disque.
   ![image](https://github.com/user-attachments/assets/21c66124-802b-4619-8a13-6a2e7659d9ab)

12. **Configurer le miroir des paquets Debian**
   Sélectionnez le serveur le plus proche de vous.
   ![image](https://github.com/user-attachments/assets/37ec5695-7a34-47de-816a-2d4a1e5f35ef)

13. **Installer GRUB**
   ![image](https://github.com/user-attachments/assets/7d433126-95bd-4810-8442-d3652fcc1de9)

14. **Redémarrer la machine**
   ![image](https://github.com/user-attachments/assets/6c9a250f-c650-4649-a059-8cce74349d65)

### Démarrage et login à la VM 

Une fois redémarrée, vous pouvez vous connecter à la VM soit avec le compte root, soit avec l'utilisateur standard. 
![image](https://github.com/user-attachments/assets/a0ec1c78-9f58-4ad9-8c76-3aceeaae98a6)

## Suite de la configuration

Il est préférable de configurer la VM0 en tant que routeur avant de passer à la configuration des autres VMs. 

### Configuration de VM0 routeur

#### Mise à jour de la VM

```bash
sudo apt update
sudo apt upgrade
```

#### Configuration des interfaces réseau

Utilisez `ip a` pour vérifier la configuration actuelle. Modifiez le fichier `/etc/network/interfaces` pour ajouter la configuration des autres interfaces réseau (ens19 et ens20) :

```bash
nano /etc/network/interfaces
```

Redémarrez ensuite le service réseau :

```bash
systemctl restart networking
```

#### Activer le routage IP

Activez temporairement le routage :

```bash
sysctl -w net.ipv4.ip_forward=1
```

Pour activer le routage de manière permanente, modifiez `/etc/sysctl.conf` :

```bash
net.ipv4.ip_forward = 1
sysctl -p
```

#### Configurer la NAT pour l'accès Internet

Installez `iptables-persistent` :

```bash
apt install iptables-persistent
```

Configurez la règle NAT :

```bash
iptables -t nat -A POSTROUTING -o ens18 -j MASQUERADE
iptables-save > /etc/iptables/rules.v4
```

## Vérifications et tests

Vérifiez la connectivité réseau avec `ip route` et `ip a` sur VM0.

Effectuez un `ping` depuis VM1 pour vérifier l'accès à Internet :

```bash
ping 8.8.8.8
```

Testez également la communication entre VM1 et VM2 avec un `ping` :

```bash
ping 192.168.2.10
```

---

# Problèmes rencontrés

1. **Problème de connexion RDP** : Problème général avec le **jump**, rapidement résolu par les administrateurs réseau.
   ![image](https://github.com/user-attachments/assets/285d3145-bd87-49f0-937a-0feca01535ea)

2. **Visibilité des VMs sur hyp-1** : Les hyperviseurs étudiants n’étaient plus visibles sur **hyp-1**, bien qu’ils soient fonctionnels.

3. **Problème de résolution DNS** : Une mauvaise configuration initiale du DNS

 a empêché la connexion à Internet. Corrigé en modifiant `/etc/resolv.conf` avec 8.8.8.8 comme DNS.

# Références

- [Documentation officielle Proxmox](https://www.proxmox.com/en/proxmox-ve)
- [Guide d'administration réseau Debian](https://wiki.debian.org/NetworkConfiguration)
- [Tutoriel sur ZFS](https://openzfs.org/wiki/Main_Page)
- [Qu'est ce qu'un hyperviseur et les types d'hyperviseurs](https://www.purestorage.com/fr/knowledge/what-is-a-bare-metal-hypervisor.html)
- [SLA](https://wiki.debian.org/NetworkConfiguration)
- [PAM vs PVE](https://www.reddit.com/r/Proxmox/comments/kw1nef/eli5_pam_vs_pve_authentication_server/)
- [ProxMox installation step by step](https://phoenixnap.com/kb/install-proxmox)
```