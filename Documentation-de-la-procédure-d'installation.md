# Introduction

*Proxmox Virtual Environment (VE)* est un hyperviseur de type "bare metal", basé sur la technologie KVM et avec une interface graphique reposant sur Debian. Cela signifie que les logiques réseau utilisées dans Proxmox sont très proches de celles de Debian.

L'objectif de ce laboratoire est de construire une infrastructure virtuelle complète sur une série d'hyperviseurs partagés entre plusieurs groupes, dans le cadre des cours d'administration et de sécurité des réseaux pratiques.

Les serveurs sont mis à disposition en mode **best effort**, ce qui signifie que le service est fourni sans garantie formelle de disponibilité ou de performance. Contrairement à un **Service Level Agreement (SLA)**, cette infrastructure peut subir des interruptions ou des variations de performances sans répercussions directes pour l'institution.

# Procédure de configuration

## Compréhension de l'infrastructure

L'EPHEC met à disposition un ensemble de quatre hyperviseurs physiques : **hyp-1**, **hyp-2**, **hyp-3**, et **hyp-4**. Chaque groupe travaille sur un hyperviseur spécifique, et notre groupe a accès à une VM sur le nœud **hyp-1**.

Notre tâche consiste à configurer une machine virtuelle dédiée appelée **hyp-stu-111**, qui sert d’hyperviseur étudiant. Cela nous permet de déployer et de gérer nos propres machines virtuelles à l’intérieur de cet hyperviseur étudiant.

![Architecture des hyperviseurs](https://github.com/user-attachments/assets/949471df-f465-42dc-84d2-db2ee7d26685)

_Figure 1: Architecture des hyperviseurs utilisés dans ce laboratoire._

## Connexion à notre machine virtuelle

Pour accéder à l'hyperviseur principal, nous devons nous connecter via l'une des URL suivantes, selon l’hyperviseur utilisé par notre groupe :
- https://hyp-01.lssystem.be
- https://hyp-02.lssystem.be
- https://hyp-03.lssystem.be
- https://hyp-04.lssystem.be

En utilisant les identifiants fournis (**stuGID**, par exemple **stu11**) et le mot de passe initial (**Test1234**), nous pouvons accéder à notre machine virtuelle **hyp-stu-111**.

![Interface de connexion Proxmox](https://github.com/user-attachments/assets/5710fc73-6513-45bb-b8a0-786c605f0ed1)

_Figure 2: Interface de connexion à l’hyperviseur Proxmox._

### Authentification

Lors de la connexion, il est crucial de sélectionner le **Proxmox VE Authentication Server** et non **Linux PAM standard authentication**, car nous utilisons l'authentification interne de Proxmox.

![Sélection du type d’authentification](https://github.com/user-attachments/assets/f51d8731-ccf2-4f77-91a1-1071e1b9db50)

_Figure 3: Sélection du type d’authentification._

**Proxmox VE Authentication Server** est un système d'authentification interne à Proxmox. Les utilisateurs sont directement gérés et stockés dans la base de données de Proxmox VE. À l'inverse, **Linux PAM Standard Authentication** (*Pluggable Authentication Modules*) est un mécanisme d'authentification utilisé dans la plupart des distributions Linux, permettant à Proxmox d’utiliser le système d'authentification Linux sous-jacent.

Une fois connecté, nous devons immédiatement changer le mot de passe pour garantir la sécurité de l'hyperviseur en cliquant sur l'icône utilisateur en haut à droite, puis en choisissant "Password".

![Changement du mot de passe](https://github.com/user-attachments/assets/e0bfc796-66c5-4e85-ab98-98d3dab70dbb)

_Figure 4: Changement du mot de passe initial pour améliorer la sécurité._

## Installation de Proxmox sur hyp-stu-111

Après avoir modifié le mot de passe, nous procédons à l'installation de Proxmox sur notre machine virtuelle.

1. **Lancement de l'installation via l'onglet Console** : L’installation graphique (GUI) est choisie pour simplifier la configuration des interfaces réseau.

   <img width="400" alt="install-proxmox-start-screen" src="https://github.com/user-attachments/assets/12d6a90d-1531-4618-b3e8-07b945e48b40">

2. **Acceptation de la licence (EULA)**.

   <img width="400" alt="agree-to-the-eula" src="https://github.com/user-attachments/assets/ce28eac7-6bf3-466e-8437-50468676c55d">

3. **Sélection du disque de 8 Go** pour l’installation.

   <img width="400" alt="select-hard-disk" src="https://github.com/user-attachments/assets/39a942dd-83b0-4639-a4a5-509831e6dd8c">

4. **Configuration de la localisation et du fuseau horaire** pour assurer la cohérence des logs et des tâches planifiées.

   <img width="400" alt="select-location-and-time-zone" src="https://github.com/user-attachments/assets/4cb23a46-dcef-4391-b8cb-7a0dc08f656c">

5. **Définition d’un mot de passe root sécurisé** pour renforcer la sécurité.

   <img width="400" alt="choose-root-password" src="https://github.com/user-attachments/assets/06897bd3-8182-420e-9feb-98e5a9466a2b">

6. **Configuration réseau** : L’adresse IP utilisée pour notre hyperviseur est **172.16.0.11/24**, avec **172.16.0.1** comme passerelle et **1.1.1.1** comme DNS. Le nom de domaine complet (FQDN) est défini comme **hyp-stu-111.ephec.lab**.

   <img width="400" alt="proxmox-network-configuration" src="https://github.com/user-attachments/assets/43c3104a-292d-4111-a441-13b91ca5ea53">

Une fois ces étapes complétées, l'installation démarre, et un redémarrage de la machine sera nécessaire pour finaliser le processus.

## Connexion au jump

Une fois l’installation terminée, Proxmox fournit une adresse IP pour accéder à l'interface via un navigateur. Toutefois, l'accès direct à ce réseau depuis l'extérieur n'est pas possible dans notre contexte. Nous devons utiliser un **jump** dans le réseau EPHEC pour nous connecter.

Sur Windows, cela se fait via le **Remote Desktop Protocol (RDP)**, un protocole permettant de se connecter à un serveur ou à un bureau distant.

![Connexion RDP](https://github.com/user-attachments/assets/6bfb0211-c167-4522-a556-fd620de35d51)

_Figure 5: RDP sur Windows._

L’adresse IP du jump pour l'hyperviseur 1 est **193.190.65.82:33891**.

![Connexion au jump via RDP](https://github.com/user-attachments/assets/f8747bf6-bd90-4270-8327-c79e53d14b58)

_Figure 6: Connexion au jump via RDP._

Vous verrez ensuite une fenêtre de connexion demandant un login et un mot de passe, qui sont généralement **stuGID** et le mot de passe modifié au début du laboratoire. **Si cela ne fonctionne pas, essayez le mot de passe par défaut Test1234**.

![Page de connexion au jump](https://github.com/user-attachments/assets/7ea34e9f-f964-45f8-ad12-48e4e073117c)

_Figure 7: Page de connexion au jump._

Une fois connecté, nous ouvrons un navigateur sur le Jump et saisissons l'IP donnée à la fin de l'installation de Proxmox sur **hyp-stu-111** pour accéder à l'authentification.

![Authentification à l'hyperviseur student](https://github.com/user-attachments/assets/bae67f37-7d68-4623-9aaf-53b80d139ab9)

_Figure 8: Authentification à l'hyperviseur student._

Nous utilisons cette fois l’authentification **Linux PAM** pour accéder à l’hyperviseur, car il s’agit d’une authentification liée à l’installation du système Debian. Nous utiliserons le login et le mot de passe définis lors de l'installation de Proxmox, c'est-à-dire root et le mot de passe choisi.

![Page de configuration Proxmox](https://github.com/user-attachments/assets/654f0931-2dc0-479c-af6f-99765e1cf431)

_Figure 9: Page de configuration Proxmox hyp-stu-111._

## Configuration de hyp-stu-111

Dans l’interface Proxmox, sélectionnons le nœud **hyp-stu-111** et allons dans l'onglet **System > Network**. Là, nous créons deux **Linux Bridges** en laissant les paramètres par défaut.

![Création de Linux Bridges](https://github.com/user-attachments/assets/761b202a-5a1b-430b-b80c-dab607e838ab)

Ensuite, nous appuyons sur "Appliquer la configuration" pour rendre les nouveaux bridges actifs.

Dans l'onglet **Disques > ZFS**, nous créons un nouveau volume ZFS avec les deux disques disponibles, que nous nommons **VMs**. Ce disque sera l'espace alloué pour les différentes VMs.

![Création du volume ZFS](https://github.com/user-attachments/assets/ce48eb13-c9de-4a04-a7d7-ba282924c3ed)

Ensuite, dans **Stockage > Local > Images ISO**, nous téléchargeons l'image du système d'exploitation que nous utiliserons pour créer nos VMs.

![Téléchargement d'ISO](https://github.com/user-attachments/assets/6673c912-5302-47b2-833f-665683a2f358)

## Machines Virtuelles

Nous allons ensuite créer trois machines virtuelles :
- La première connectée à **vmbr1** que nous appellerons **VM1**.
- La deuxième connectée à **vmbr2** que nous appellerons **VM2**.
- La troisième connectée à **vmbr1** et **vmbr2**, servant de routeur entre les deux bridges et également reliée à Internet via **vmbr0**, que nous appellerons **VM0**.

Voici le schéma réseau que nous avons imaginé en respectant les consignes données pour notre réseau de VMs :

![Schéma du réseau de VMs](https://github.com/user-attachments/assets/b945a92e-2b31-4e02-b790-ad5dc23b4a35)

## Création des VMs

Voici les étapes pour créer une VM sur Proxmox. Il y a deux façons de le faire : soit en faisant un clic droit sur le nœud, soit en utilisant le bouton en haut à droite.

![Création d'une VM](https://github.com/user-attachments/assets/3aea3857-3f63-4d09-8857-4ebc5f51658b)

L'interface de création apparaîtra.

1. **Définir le nom de la VM** : Donnons un nom à la machine, par exemple **VM0**, **VM1** et **VM2** pour nos différentes machines.

![Définir le nom de la VM](https://github.com/user-attachments/assets/1ce6c698-93ef-4890-b070-b763ae2a7c75)

2. **Choisir l'ISO** : Sélectionnons l'ISO à utiliser, ici **Debian**, téléchargé lors des étapes précédentes.

![Choisir l'ISO](https://github.com/user-attachments/assets/1cd421a1-7ac4-4ccf-b6d8-916b5cc5c2da)

3. **Configurer la taille du disque** : Utilisons 4 Go de disque pour chaque machine virtuelle.

![Configurer la taille du disque](https://github.com/user-attachments/assets/4691ff2d-883f-4c14-9108-78da6d5600fc)

4. **Assigner le(s) bridge(s) réseau** : Dans l'onglet réseau, attribuons le bridge lié à la VM. Dans le cas de **VM1** et **VM2**, il n'y a qu'un seul bridge à spécifier. Pour **VM0**, nous ajouterons les interfaces après la création de la VM.

![Assigner les bridges réseau](https://github.com/user-attachments/assets/5b829123-d367-464a-b0ae-e0b6bf2e9f60)

Toutes nos machines virtuelles sont créées de la même manière, en modifiant les paramètres spécifiques comme le nom et le bridge. Les autres pages sont laissées à leurs valeurs par défaut. Toutefois, les onglets **Processeur** et **Mémoire** peuvent être ajustés selon les besoins.

## Ajout d'interface réseau pour VM0

Comme mentionné précédemment, lors de la création de **VM0**, nous ne pouvons choisir qu'un seul bridge, car une seule interface réseau est disponible. Pour résoudre cela, nous allons dans **Machine virtuelle > VM0 > Hardware** et ajoutons deux interfaces réseau liées aux bridges 1 et 2.

![Ajout d'une interface réseau](https://github.com/user-attachments/assets/55bcdfc5-7486-4e88-92cd-3ad5471d2aa9)

Passons à la configuration des VMs.

## Démarrer et configurer les machines virtuelles

Nous allons démarrer les machines virtuelles et les configurer, en commençant par **VM0**, qui aura une installation légèrement différente des autres à cause de ses trois interfaces réseau. L'exemple qui suit montre l'installation de **VM0**.

### Étapes d'installation de Debian via l'interface graphique :

1. **Démarrer la machine virtuelle** : Sélectionnons l'option `Installation graphique`.

![Démarrage de l'installation](https://github.com/user-attachments/assets/094c9b11-2a8e-4d37-af66-a0689dce2f6d)

2. **Choisir les paramètres régionaux** : Sélectionnons la langue et le pays appropriés pour notre installation, ainsi que les paramètres régionaux pour définir le fuseau horaire. Nous choisissons **français** et **Belgique**.

![Choix des paramètres régionaux](https://github.com/user-attachments/assets/c84093fa-3cb6-4d58-8b1c-26a1f841f878)

3. **Configurer le clavier** : Choisissez la configuration de clavier correspondant à notre environnement, ici **AZERTY belge**.

![Configurer le clavier](https://github.com/user-attachments/assets/071a859b-7657-4b45-a6b9-6762211a19be)

4. **Choix de l'interface réseau (étape spécifique à VM0)** : **VM0** possède plusieurs interfaces réseau, donc il nous est demandé d'en choisir une principale. Nous choisissons **ens18**, correspondant à **vmbr0**, car cela permet d'établir une connexion à Internet dès le départ.

![Choix de l'interface réseau](https://github.com/user-attachments/assets/fa25ac6a-04c6-490e-8dd1-c8b45761e6fc)

5. **Tentative de configuration DHCP** : La tentative échoue, car nous ne disposons pas d'un serveur DHCP.

![Échec de configuration DHCP](https://github.com/user-attachments/assets/dd1f64ba-bc11-41e5-90af-6857963f02c9)

6. **Configurer manuellement l'adresse IP et le masque de sous-réseau** : Entrez les adresses IP des machines ainsi que leur masque de sous-réseau.
- VM0 : **172.16.0.1_GID_**
- VM1 : **192.168.1.10**
- VM2 : **192.168.2.10**

![Configurer manuellement l'adresse IP](https://github.com/user-attachments/assets/4eb9aa30-3795-4ee5-8762-3f533af7aad2)

Notre masque de sous-réseau est un /24, imposé sur le **bridge 0**.

![Configurer le masque de sous-réseau](https://github.com/user-attachments/assets/c030f10c-3052-4bb5-9ec4-8a3252772153)

7. **Définir la passerelle par défaut** : Pour **VM0**, la passerelle est **172.16.0.1**. Pour les autres VMs, la passerelle est l'interface reliant à **VM0**.

![Définir la passerelle par défaut](https://github.com/user-attachments/assets/b0926fff-fff4-4d7e-9a29-d7698188f391)

8. **Configurer le serveur DNS** : Utilisons le serveur DNS de Google : **8.8.8.8**.

![Configurer le serveur DNS](https://github.com/user-attachments/assets/140f06e9-bdd9-4285-a76c-610902aac780)

9. **Définir le nom de la machine, le domaine et le mot de passe système** : Nommons la machine **VM0**, **VM1** ou **VM2** et donnons un mot de passe sécurisé.

![Définir le nom de la machine](https://github.com/user-attachments/assets/5f4f44a1-4f03-4a8f-a544-cb979c38f38a)

10. **Créer un utilisateur** : Créons un utilisateur avec des privilèges limités pour des raisons de sécurité.

![Créer un utilisateur](https://github.com/user-attachments/assets/59564e0f-b6df-453a-a63d-004692fff4e3)

11. **Partitionner le disque** : Utilisons tout le disque pour la partition principale.

![Partitionner le disque](https://github.com/user-attachments/assets/21c66124-802b-4619-8a13-6a2e7659d9ab)

12. **Configurer les dépôts de paquets** : Choisissons un miroir de dépôt Debian proche de nous. Nous n'avons pas de proxy

.

![Configurer les dépôts de paquets](https://github.com/user-attachments/assets/37ec5695-7a34-47de-816a-2d4a1e5f35ef)

13. **Configurer GRUB** : GRUB est indispensable pour démarrer l'OS.

![Configurer GRUB](https://github.com/user-attachments/assets/7d433126-95bd-4810-8442-d3652fcc1de9)

Une fois l'installation terminée, un redémarrage est nécessaire. 

---

La suite des étapes est similaire pour les autres machines, à l'exception de la configuration des interfaces réseau ainsi que tout ce qui est spécifique au réseau et à la machine. Si vous avez commencer par les autres machines avant VM0 vous ne pourrez pas faire les étapes qui servirons au téléchargement des paquets en ligne. Vous devriez pouvoir passer l'erreur et le faire plus tard.

## Configuration des interfaces réseau sur VM0

La commande `ip a` nous montre que **ens18** (le **bridge 0**) a bien été configuré. Si vous vous êtes trompé d'interface, vérifiez avec `ip a` pour identifier les interfaces correctes.

Modifiez ensuite le fichier **/etc/network/interfaces** avec les adresses IP des interfaces reliées aux **bridges 1 et 2**, puis activez les nouvelles interfaces avec :

```bash
systemctl restart networking
```

![Résultat de la configuration](https://github.com/user-attachments/assets/69e4a937-0bb2-4600-8fe3-19aa3f6207b4)

### Activer le routage IP

Pour permettre à **VM0** de router le trafic entre les réseaux **192.168.1.0/24** et **192.168.2.0/24** et vers Internet :

1. Activez le routage temporairement :

```bash
sysctl -w net.ipv4.ip_forward=1
```

2. Activez-le de manière permanente en modifiant **/etc/sysctl.conf** :

```bash
net.ipv4.ip_forward = 1
```

Appliquez les changements avec :

```bash
sysctl -p
```

### Configurer la NAT pour l'accès Internet

Installez **iptables-persistent** pour sauvegarder les règles de NAT :

```bash
apt install iptables-persistent
```

Puis configurez la NAT :

```bash
iptables -t nat -A POSTROUTING -o ens18 -j MASQUERADE
iptables-save > /etc/iptables/rules.v4
iptables -L
```

## Vérifications et tests de communication

Nous avons maintenant configuré toutes les machines virtuelles. Effectuons des tests pour vérifier que notre réseau fonctionne correctement.

- Depuis **VM0**, vérifiez les routes et interfaces avec `ip route` et `ip a`.

- Depuis **VM1**, vérifiez la connectivité avec un ping vers **8.8.8.8** pour tester l'accès à Internet.

![Test ping Internet](https://github.com/user-attachments/assets/5d1ea849-98a2-42fc-b06a-4e4129228f5a)

Vérifiez également la communication entre les machines virtuelles avec un ping entre **VM1** et **VM2**.

---

# Problèmes rencontrés

1. **Problème de connexion RDP** : À un moment, la connexion RDP n’était pas fonctionnelle en raison d’un problème général avec le **jump**, rapidement résolu par les administrateurs réseau.

![Erreur de connexion RDP](https://github.com/user-attachments/assets/285d3145-bd87-49f0-937a-0feca01535ea)
_Erreur de connexion RDP._

2. **Visibilité des VMs sur hyp-1** : Nos hyperviseurs étudiants n’étaient plus visibles sur **hyp-1**, bien qu’ils soient toujours fonctionnels.

3. **Problème de résolution DNS** : Lors de la première installation, nous avions mal configuré le serveur de noms. Pour résoudre ce problème, modifiez **/etc/resolv.conf** en ajoutant **8.8.8.8** comme serveur DNS.

# Références

- [Documentation officielle Proxmox](https://www.proxmox.com/en/proxmox-ve)
- [Guide d'administration réseau Debian](https://wiki.debian.org/NetworkConfiguration)
- [Tutoriel sur ZFS](https://openzfs.org/wiki/Main_Page)
- [Qu'est ce qu'un hyperviseur et les types d'hyperviseurs](https://www.purestorage.com/fr/knowledge/what-is-a-bare-metal-hypervisor.html)
- [SLA](https://wiki.debian.org/NetworkConfiguration)
- [PAM vs PVE](https://www.reddit.com/r/Proxmox/comments/kw1nef/eli5_pam_vs_pve_authentication_server/)
- [ProxMox installation step by step](https://phoenixnap.com/kb/install-proxmox)
