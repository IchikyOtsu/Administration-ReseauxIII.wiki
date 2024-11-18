# Groupe 11 
* Delcroix Brice
* Istas Loan
* Delcorte Maxime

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

Il s'agit de la méthode d'authentification, en résumé **Proxmox VE Authentication Server** est un système d'authentification interne à Proxmox. Les utilisateurs sont directement gérés et stockés dans la base de données de Proxmox VE.

Tandis que, **Linux PAM Standard Authentication** (*Pluggable Authentication Modules*) est un mécanisme d'authentification standard utilisé dans la plupart des distributions Linux. Il permet à Proxmox d'utiliser le système d'authentification des comptes Linux sous-jacents.

Une fois connecté, nous devons immédiatement changer le mot de passe pour garantir la sécurité de l'hyperviseur. Cela se fait en cliquant sur l'icône utilisateur en haut à droite, puis en choisissant "Password".

![Capture d'écran 2024-10-18 005047](https://github.com/user-attachments/assets/e0bfc796-66c5-4e85-ab98-98d3dab70dbb)

_Figure 4: Changement du mot de passe initial pour améliorer la sécurité._

## Installation de Proxmox sur hyp-stu-111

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

## Connexion au jump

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

## Configuration de hyp-stu-111

Dans l’interface Proxmox, on sélectionne le *node* hyp-stu-111 et on va dans l'onglet **System>Network**. La on crée deux Linux Bridges en laissant les paramètres par défauts.
![image](https://github.com/user-attachments/assets/761b202a-5a1b-430b-b80c-dab607e838ab)

Ensuite nous appuyons sur "appliquer la configuration" afin de rendre les nouveaux bridge actif.

Dans l'onglet **Disques>ZFS** nous créons un nouveau volume zfs avec les deux disques disponibles. Nous le nommons VMs. Ce disque sera l'espace alloué pour les différentes VMs.
![image](https://github.com/user-attachments/assets/ce48eb13-c9de-4a04-a7d7-ba282924c3ed)

On retourne ensuite dans l'onglet stockage>local>Images ISO qui nous permet via une url de télécharger l'image du système d'exploitation que nous utiliserons pour créer nos VMs.
![image](https://github.com/user-attachments/assets/6673c912-5302-47b2-833f-665683a2f358)

## Machines Virtuelles

Nous allons ensuite créer trois machines virtuelles :

- La première connectée à **vmbr1** que nous appellerons VM1
- La deuxième connectée à **vmbr2** que nous appellerons VM2
- La troisième connectée à **vmbr1** et **vmbr2** pour servir de routeur entre les deux bridges et qui sera également relié à internet via **vmbr0** que nous appellerons donc VM0.

Voilà le schéma que nous avons imaginé en respectant les consignes données pour notre réseau de VMs :

![image](https://github.com/user-attachments/assets/b945a92e-2b31-4e02-b790-ad5dc23b4a35)

## Création des VMs

Voilà les étapes pour créer une VM sur Proxmox, il existe deux bouton à cet effet, soit en faisant clic droit sur le nœud ou en utilisant le bouton en haut à droite.

![image](https://github.com/user-attachments/assets/3aea3857-3f63-4d09-8857-4ebc5f51658b)

L'interface de création apparaitra.

1. **Définir le nom de la VM**  
   La première page demande de renseigner le nom de la machine, nous avons décider d'utiliser VM0, VM1 et VM2 pour nos différentes machines.

   ![image](https://github.com/user-attachments/assets/1ce6c698-93ef-4890-b070-b763ae2a7c75)

2. **Choisir l'ISO**  
   Il nous faut ensuite choisir l'ISO à utiliser, ici : Debian que nous avons télécharger lors des étapes précédentes sur l'hyperviseur.

   ![image](https://github.com/user-attachments/assets/1cd421a1-7ac4-4ccf-b6d8-916b5cc5c2da)

3. **Configurer la taille du disque**  
   Nous utilisons ensuite 4Go de disque pour chaques machines virtuelles.

   ![image](https://github.com/user-attachments/assets/4691ff2d-883f-4c14-9108-78da6d5600fc)

4. **Assigner le(s) bridge(s) réseau**  
   Dans l'onglet réseau on attribue le bridge lié à la VM. Dans le cas de VM1 et 2 nous n'avons qu'un seul bridge à spécifier mais dans le cas de VM0 il faudra règler ça après la création car durant la création de la VM nous ne disposons que d'une seule interface.

   ![image](https://github.com/user-attachments/assets/5b829123-d367-464a-b0ae-e0b6bf2e9f60)

Toutes nos machines virtuelles sont crées de la même manière en modifiant bien les paramètres spécifique comme le nom et le bridge. Les pages que nous avons passé nous les avons laissé à leurs valeurs par défaut cependant l'onglet processeur et mémoire peuvent être modifiée selon les besoins.

## Ajout d'interface réseau pour VM0

Comme dit précédemment, lors de la création de la VM0 nous ne pouvons choisir qu'un seul bridge. C'est normal car nous ne disposons que d'une seule interface réseau. Pour règler ce problème il nous faut en folder view aller dans Machine virtuelle > la VM0 > Hardware (matériel) et d'ajouter deux interface réseaux lié au bridges 1 puis 2.

![image](https://github.com/user-attachments/assets/55bcdfc5-7486-4e88-92cd-3ad5471d2aa9)
![image](https://github.com/user-attachments/assets/47d8160a-c8c7-4387-8284-019790330284)
![image](https://github.com/user-attachments/assets/7ca06e4c-def7-4918-be58-aa2298f4ab39)

Passons à la configuration des VMs.

## Démarrer et configurer les machines virtuelles

Nous allons démarrer les machines virtuelles et les configurer, nous allons commencer par VM0 qui aura une installation légèrement différente des autres, en cause ses trois interfaces réseaux.  
L'exemple qui suit montre l'installation de la VM0.

### Étapes d'installation de Debian via l'interface graphique :

1. **Démarrer la machine virtuelle**  
   On sélectionne l'option Installation graphique.

   ![image](https://github.com/user-attachments/assets/094c9b11-2a8e-4d37-af66-a0689dce2f6d)

2. **Choisir les paramètres régionaux**  
   On sélectionne la langue et le pays appropriés pour notre installation, ce langage sera également celui installé par défaut sur notre système. Nous sélectionnons français. Ensuite nous pouvons choisir les paramètres régionaux afin de définir le fuseau horaire. Nous sélectionnons Belgique.

   ![image](https://github.com/user-attachments/assets/c84093fa-3cb6-4d58-8b1c-26a1f841f878)

3. **Configurer le clavier**  
   Choisissez la configuration de clavier correspondant, nous travaillons sur des clavier azerty Belge.

   ![image](https://github.com/user-attachments/assets/071a859b-7657-4b45-a6b9-6762211a19be)

4. Étape spécifique à VM0 : **Choix de l'interface réseau.**  
   Notre VM0 possède plusieurs interfaces réseau, le système nous demande donc de choisir la principale. Nous sommes dans la possibilité que d'en configurer une seule les autres devrons être configurer après l'installation. Nous choisissons ens18 qui correspond au bridge 0 relié à internet car cela nous permettra de télécharger certains paquets qui nécéssite une connexion lors de l'installation. Nous désirons mettre en place la liaison à internet en premier afin d'avoir ce choix sur toutes les autres VM. Si vous commencez par une autre interface ou VM vous aurez simplement à passer l'étape de téléchargement et la faire plus tard.

   ![image](https://github.com/user-attachments/assets/fa25ac6a-04c6-490e-8dd1-c8b45761e6fc)

4. **Tentative de configuration DHCP**  
   La tentative de configuration DHCP échoue, ce qui est normal car nous ne disposons pas d'un serveur DHCP.

   ![image](https://github.com/user-attachments/assets/dd1f64ba-bc11-41e5-90af-6857963f02c9)

5. **Configurer le réseau manuellement**  
   Sélectionnez l'option pour configurer le réseau manuellement.

   ![image](https://github.com/user-attachments/assets/231345f3-7518-4994-8f36-fe0c44039b16)

6. **Configurer l'adresse IP et le masque de sous-réseau**  
   Entrez l'adresse IP de la machine ainsi que son masque de sous-réseau :

   - VM0 : 172.16.0.1_GID_
   - VM1 : 192.168.1.10
   - VM2 : 192.168.2.10  
     Conformément à ce que notre groupe à définit pour le réseau, bien entendu il s'agit d'un choix que vous devez faire tant que c'est cohérent.

   ![image](https://github.com/user-attachments/assets/4eb9aa30-3795-4ee5-8762-3f533af7aad2)

Notre masque de sous réseau sera un /24 (imposé sur le bridge 0).

![image](https://github.com/user-attachments/assets/c030f10c-3052-4bb5-9ec4-8a3252772153)

7. **Définir la passerelle par défaut**  
   Nous donnons ensuite la passerelle par défaut, nous configurons l'interface du bridge 0 donc ça sera 172.16.0.1, pour les autres VMs ça sera l'interface qui les relies à la VM0 que nous avons définit : 192.168.1.1 et .

   ![image](https://github.com/user-attachments/assets/b0926fff-fff4-4d7e-9a29-d7698188f391)

8. **Configurer le serveur DNS**  
   Nous n'avons aucun serveur de nom dans notre réseau, nous utilisons le serveur DNS de Google : 8.8.8.8.

   ![image](https://github.com/user-attachments/assets/140f06e9-bdd9-4285-a76c-610902aac780)

9. **Définir le nom de la machine, le domaine et le mot de passe système**  
   Nous définnissons le nom de la machine qui sera VM0, 1 et 2, le domaine qui sera formation.lab. Et le mot de passe qui vous permettra d’accéder au root de votre VM.

   ![image](https://github.com/user-attachments/assets/5f4f44a1-4f03-4a8f-a544-cb979c38f38a)
   ![image](https://github.com/user-attachments/assets/fdd97c7e-f373-4aeb-aae8-33fe37f10027)
   ![image](https://github.com/user-attachments/assets/c76cdc03-eb18-47c2-857e-b237a07fe1c2)

10. **Créer un utilisateur**  
    Il nous est demandé ensuite de choisir un nom pour l'utilisateur de bas niveau, effectivement à part quand vous avez besoin de permission spécifiques il est recommandé d'utiliser le moins de droit possible.

    ![image](https://github.com/user-attachments/assets/59564e0f-b6df-453a-a63d-004692fff4e3)
    ![image](https://github.com/user-attachments/assets/cced95fb-6a3b-461b-a59f-5aafe58eabb0)

11. **Partitionner le disque**  
    Pour le disque nous choisissons d'utiliser un disque entier avec une assistance du programme d'installation. On choisit ensuite le disque qui est la partie du storage VMs que nous avons attribué à la VM. et nous décidons de mettre tout dans une seule partition.

    ![image](https://github.com/user-attachments/assets/21c66124-802b-4619-8a13-6a2e7659d9ab)
    ![image](https://github.com/user-attachments/assets/03c55493-5abe-4076-9355-3cdf7af3db61)
    ![image](https://github.com/user-attachments/assets/e47ff2bc-e2f6-4a1f-bb4f-4278182ac2fa)

Il s'agit de la disposition la plus simple, ensuite il ne nous reste plus qua appliquer les changements et d'accepter le formatage du disque.

![image](https://github.com/user-attachments/assets/dd58747f-5ba5-4349-845e-deb41a4713a4)
![image](https://github.com/user-attachments/assets/68997b2b-2c3b-4388-98e5-deacb5f677e2)

13. **Configurer l'outils de gestion des paquets**  
    On sélectionne non afin de pouvoir continuer, nous n'avons pas d'autres support d'installation. Appuyer sur oui vous renverra à cette étape indéfiniment.

    ![image](https://github.com/user-attachments/assets/f6880416-6f63-4075-9e42-157046685750)

Configurez le miroir de l'archive Debian et sélectionner celui le plus proche de vous.

![image](https://github.com/user-attachments/assets/37ec5695-7a34-47de-816a-2d4a1e5f35ef)
![image](https://github.com/user-attachments/assets/431159b7-3b58-43b8-8c52-8e1dc3471c78)

Nous n'avons pas de mandataire HTTP à ce stade (proxy), pour le moment nous laissons cette étape vide.

![image](https://github.com/user-attachments/assets/a80cc065-5bf8-429c-ac08-a42a2f87c82b)

14. **Popularity-contest**  
    Cette étape est facultative, cela concerne la collecte de données afin de nous les monitorer. Ce choix est modifiable à tout moment, notre réponse n'impactera pas la suite.

    ![image](https://github.com/user-attachments/assets/e7e2b243-ddaa-45d4-9464-040d84bc9383)

15. **Sélection des logiciels**  
    Il faut désormais installer les ensembles logiciel nécessaires à nos besoins. Cette étape n'est possible que si vous avez configurer la liaison à internet. Ou que vous configurer VM0 avec la bonne ip et le bon serveur dns.

    ![image](https://github.com/user-attachments/assets/03c7396a-021b-4664-a0d0-835d66c763fd)

Nous prenons uniquement les dépendances par défaut car nous ne disposons pas d'énormément de place, mais libre à vous de choisir ce qui vous plait. Toute installation peux se faire après la configuration pour ceux qui n'aurais pas commencé par la liaison internet.

16. **Programme de démarrage GRUB**  
    GRUB permet de booter l'OS, il est indispensable à l'installation.

    ![image](https://github.com/user-attachments/assets/7d433126-95bd-4810-8442-d3652fcc1de9)

Nous choisissons ensuite ou le logiciel sera stocké :

![image](https://github.com/user-attachments/assets/53694b84-9720-4d40-a701-019ffe3a9221)

Une fois l'installation terminée un redémarrage vas être proposé, évidemment il est nécéssaire pour continuer. Une fois fait la configuration de l'os est terminée.

![image](https://github.com/user-attachments/assets/6c9a250f-c650-4649-a059-8cce74349d65)

### Démarrage et login à la VM

Une fois l'installation terminée la machine va démarrer et un boot effectué, on nous demande un login et un mot de passe. Il y a deux choix, soit on utilise le login et mot de passe de l'user créer durant l'installation ou on utilise le login et mot de passe du root. Notons qu'il est possible de passer root en se connectant à l'utilisateur puis en exécutant la commande su puis en entrant le mot de passe root.

![image](https://github.com/user-attachments/assets/a0ec1c78-9f58-4ad9-8c76-3aceeaae98a6)

## Suite de la configuration

Nous pouvons soit configurer le routage sur la VM0 ou commencer par installer les autres VM, elle ne disposerons pas d'internet et n'aurons pas certains étapes de l'installation. Il est donc conseillé de commencer d'abord par la configuration de la VM0.

## Configuration de VM0 routeur.

Avant de commencer, n'oublions pas les basiques :

```bash
sudo apt update
sudo apt upgrade
```

### Configuration des interfaces réseau.

La commande `ip a` nous montre que durant l'installation `ens18` et le bridge 0 ont bien été configurés.

![image](https://github.com/user-attachments/assets/31b1e5a5-da3b-47a2-b6e8-f67fbae37d8c)

Si durant l'installation vous vous êtes trompé d'interface, c'est le moment de vérifier avec l’adresse physique (link/ether) quel interface est lié à quel bridge en comparant avec l'onglet hardware.

![image](https://github.com/user-attachments/assets/6b753e4e-db17-4a02-89b2-ed5f31979b19)

En super utilisateur modifions le fichier de configuration avec `nano /etc/network/interfaces` et ajoutons la configuration des autres interfaces. Les ip des interfaces vers le bridge 1 et 2 seront les défault gateway des VM 1 et 2.

![image](https://github.com/user-attachments/assets/c54de00b-f134-4da8-8ab2-ec964455cd39)

Nous utilisons la commande `systemctl restart networking` pour activer la configuration.

![image](https://github.com/user-attachments/assets/69e4a937-0bb2-4600-8fe3-19aa3f6207b4)

Pour permettre à la VM routeur de transférer les paquets entre les réseaux internes **192.168.1.0/24** et **192.168.2.0/24** et vers Internet, tu dois activer le routage IP.

### Activer le routage IP sur la VM routeur

a. Activer le routage temporairement :

```bash
sysctl -w net.ipv4.ip_forward=1
```

b. Activer le routage de manière permanente :  
   On modifie le fichier de configuration avec `nano /etc/sysctl.conf` puis en ajoutant la commande suivante :

```bash
net.ipv4.ip_forward = 1
```

Après on applique les changements :

```bash
sysctl -p
```

Si `sysctl` n'est pas reconnue il nous ajouter cette commande puis réessayer

 : `export PATH=$PATH:/sbin:/usr/sbin`.

### Configurer la NAT sur la VM routeur pour l'accès Internet

Nous allons avoir besoin d'installer une dépendance, effectuons la commande et plusieurs choix apparaitrons. Il faut choisir oui jusqu'a la fin de l'installation.

```bash
apt install iptables-persistent
```

Les commandes suivantes ont chacun un rôle précis, on commence par définir la règle de la nat, puis on sauvegarde dans le fichier de configuration et ensuite après un redémarrage on vérifie que la règle à bien été définie.

```bash
iptables -t nat -A POSTROUTING -o ens18 -j MASQUERADE
iptables-save > /etc/iptables/rules.v4
iptables -L
```

## Vérifications et tests de communications

Maintenant que toutes les Machines virtuelles sont configurées et que la VM routeur est bien configurée nous allons procéder à des commandes de test afin de vérifier si notre réseau de machines fonctionne bien.

Dans VM0 on tape `ip route` et `ip a` :

![image](https://github.com/user-attachments/assets/1f768db0-c173-4139-aa8d-3aee6505e044)

On voit que tout est bien configuré, les routes et les interfaces.

Ensuite on va dans VM 1 et fait les commandes :

- `ping 8.8.8.8` qui vérifie que notre vm est bien reliée à internet.  
  ![image](https://github.com/user-attachments/assets/5d1ea849-98a2-42fc-b06a-4e4129228f5a)  
  C'est un succès. Un traceroute nous apprend même que le ping passe par la gateway de la vm1 puis par la gateway du réseau de l'ephec.  
  ![image](https://github.com/user-attachments/assets/f47766ad-ddd4-4622-a1ab-019fd4a7dcda)

- `ping 192.168.2.10` qui vérifie si on arrive à ping la deuxième machine.  
  ![image](https://github.com/user-attachments/assets/52e99f63-2c07-475c-88fb-a3f2e5afbecd)  
  Un traceroute nous apprend que le ping passe bien par la passerelle donc l'interface du routeur VM0  
  ![image](https://github.com/user-attachments/assets/b30de9ea-25fc-47d1-9488-ebe0bc168dd7)

# Problèmes rencontrés

1. **Problème de connexion RDP** : À un moment, la connexion RDP n’était pas fonctionnelle en raison d’un problème général avec le **jump**, qui a rapidement été résolu par les administrateurs réseau.

   ![image](https://github.com/user-attachments/assets/285d3145-bd87-49f0-937a-0feca01535ea)

   _Erreur de connexion RDP._

2. **Visibilité des VMs sur hyp-1** : Nous avons également rencontré un problème où nos hyperviseurs étudiants n’étaient plus visibles sur **hyp-1**, bien qu’ils soient toujours fonctionnels. Cela n'a pas affecté la progression du laboratoire car la configuration avait déjà été effectuée.

3. **Problème de résolution DNS** : Lors de la première installation nous avons mal renseigner le serveur de nom ce qui nous à valu même avec l'interface vers internet activé de ne pas pouvoir effectuer la moindre commande d'upgrade. Pour règler le problème il suffit de faire `nano /etc/resolv.conf` et de modifier le nameserveur avec 8.8.8.8.

# Références

- [Documentation officielle Proxmox](https://www.proxmox.com/en/proxmox-ve)
- [Guide d'administration réseau Debian](https://wiki.debian.org/NetworkConfiguration)
- [Tutoriel sur ZFS](https://openzfs.org/wiki/Main_Page)
- [Qu'est ce qu'un hyperviseur et les types d'hyperviseurs](https://www.purestorage.com/fr/knowledge/what-is-a-bare-metal-hypervisor.html)
- [SLA](https://wiki.debian.org/NetworkConfiguration)
- [PAM vs PVE](https://www.reddit.com/r/Proxmox/comments/kw1nef/eli5_pam_vs_pve_authentication_server/)
- [ProxMox installation step by step](https://phoenixnap.com/kb/install-proxmox)
