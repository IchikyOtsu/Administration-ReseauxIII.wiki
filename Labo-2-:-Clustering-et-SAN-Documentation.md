# Introduction
Dans ce laboratoire, nous configurons un cluster composé de deux serveurs Proxmox pour assurer la haute disponibilité, la répartition de charge, la scalabilité ainsi que la gestion centralisée. Ce cluster inclut un système de stockage en réseau (SAN) afin de permettre un partage de stockage entre hyperviseurs.

# Prérequis
1. **VMs** : Il nous faut utiliser au moins deux des machines virtuelles du labo précédent. (voir [TP 1](https://github.com/IchikyOtsu/Administration-ReseauxIII/wiki/Documentation-de-la-proc%C3%A9dure-d'installation))
2. **Un second Proxmox** : Un deuxième hyperviseur a été mis à notre disposition, l'installation est la même que lors du laboratoire 1 (voir le lien ci-dessus).
3. **Repositories** : Lorsque nous installons Proxmox, l’installateur configure le système d’exploitation pour utiliser les repositories payants de Proxmox. Il est possible de modifier cela pour avoir les mises à jour de sécurité Proxmox sans devoir payer le support ; il suffit d’utiliser les repositories ad-hoc.
Pour ce faire, nous avons dû nous connecter en CLI à chacun de nos Proxmox, puis :
   - Supprimer le contenu du dossier `/etc/apt/sources.list.d/*`
   - Remplacer le contenu du fichier `/etc/apt/sources.list` avec le contenu ci-dessous : 

```
deb http://ftp.debian.org/debian bookworm main contrib
deb http://ftp.debian.org/debian bookworm-updates main contrib
# Proxmox VE pve-no-subscription repository provided by proxmox.com,
# NOT recommended for production use
deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription
# security updates
deb http://security.debian.org/debian-security bookworm-security main contrib
```

# Préparation du réseau
Depuis la machine jump, nous nous sommes connectés au GUI de nos deux hyperviseurs Proxmox.

Nous avons créé trois bridges sur chaque Proxmox :
- **Le Bridge SAN** : 
   - Avec l'IP `10.250.1.11` et `.211`
   - Lié à l'interface physique connectée au réseau _san_
   - Avec un MTU de 9000

![Capture d’écran 2024-11-03 234014](https://github.com/user-attachments/assets/e6439082-39d6-4733-83a0-d2f122018c74)

Remarque : Pour trouver l'interface correspondant au bon réseau, il faut regarder dans l'onglet "Hardware" des hyperviseurs de `hyp-01.lssystem.be` et comparer les adresses MAC : 

![image](https://github.com/user-attachments/assets/cc9acd33-9fb7-4a72-a8db-7a3afe484292)

![Capture d'écran 2024-11-04 012542](https://github.com/user-attachments/assets/cadc3b5f-f834-40e0-ac40-3ec84e5fab32)

- **Bridge Migration** : 
   - Avec l'IP `10.250.11.11` et `.211`
   - En comparant l'adresse MAC, on connecte au réseau _mig_ via la bonne interface

![Capture d’écran 2024-11-03 234056](https://github.com/user-attachments/assets/0bac94c3-bf37-4701-9049-b9a0c6d891bb)

- **Bridge LAN** :
   - On ne lui donne pas d'IP
   - On active les VLANs
   - En comparant l'adresse MAC, on connecte au réseau _lan_ via la bonne interface

![Capture d’écran 2024-11-03 234137](https://github.com/user-attachments/assets/575a8b1c-8927-4278-aeeb-3cab0827c786)

Et bien sûr, on n'oublie pas d'**appliquer la nouvelle configuration** à chaque machine. Voici à quoi ressemble notre configuration finale : 

![image](https://github.com/user-attachments/assets/3581e7b9-2765-4d2a-b19b-ea75ec65261a)

# **Création du Cluster** :
Sur le **premier** hyperviseur, on crée un cluster dans l'onglet **Datacenter > Cluster > Create Cluster**. 

![image](https://github.com/user-attachments/assets/c0c1e373-d4e8-462d-914d-be7423e721a9)

On le nomme `cluster-11` et on choisit le bridge de migration pour joindre le cluster. 

![Create-a-cluster-in-Proxmox-VE](https://github.com/user-attachments/assets/843837cd-91dd-4efc-84e6-c0322bd6d117)

Dans l'onglet **Datacenter > Cluster > Join Information**, à droite du bouton de création (une fois que la création a été effectuée), on récupère les informations qui permettront au deuxième hyperviseur de rejoindre le cluster. 

![image](https://github.com/user-attachments/assets/a3f5c275-70ec-41c3-ab9b-92c64a68c255)

**Datacenter > Cluster > Join Cluster** nous permet d'utiliser ces informations sur le deuxième hyperviseur afin de rejoindre le cluster. Voici une image du résultat final avec les trois boutons nécessaires aux étapes précédentes.

![image](https://github.com/user-attachments/assets/a673907d-b188-416f-9424-d0fe64247565)

Enfin, il nous faut configurer le cluster dans l'onglet **Datacenter > Options > Migration Settings** pour utiliser le réseau de migration lorsqu’il migre des machines.

![image](https://github.com/user-attachments/assets/9fe4386b-8b6a-46bb-b294-650140f88f5a)

# **Configuration du SAN** :
Nous allons maintenant configurer les espaces de stockage qui seront partagés entre nos hyperviseurs.

Dans **Datacenter > Storage > Add > iSCSI**, il faut créer un nouvel espace de stockage iSCSI.

![image](https://github.com/user-attachments/assets/aedff632-8c72-4c67-880f-ec10e1fa2862)

Le portail est `10.250.1.1`, `Nodes` doit être en *All*, et nous choisissons la target correspondant à notre groupe.

![image](https://github.com/user-attachments/assets/d23fe2ec-07e3-415c-8815-d7a1f9469848)

Au même endroit, on crée cette fois un nouveau LVM (**Datacenter > Storage > Add > LVM**), on choisit notre disque iSCSI comme stockage de base, le volume de base portant le numéro de notre groupe, on coche *shared* et on met `Nodes` à *All*.

![image](https://github.com/user-attachments/assets/97371a47-dfcb-4fb0-9aca-c382a45e38e4)

![image](https://github.com/user-attachments/assets/5f3ccceb-c56f-4bf7-809f-fad0894c3711)
