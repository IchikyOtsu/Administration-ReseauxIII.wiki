# Introduction
Dans ce laboratoire, nous configurons un cluster composé de deux serveurs Proxmox pour assurer la haute disponibilité, la répartition de charge, la scalabilité ainsi que la gestion centralisée. Ce cluster inclut un système de stockage en réseau (SAN) afin de permettre un partage de stockage entre hyperviseurs.

# Prérequis
1. **VMs** : Il nous faut utiliser au moins deux des Machines virtuelles du labo précédent. (voir [TP 1](https://github.com/IchikyOtsu/Administration-ReseauxIII/wiki/Documentation-de-la-proc%C3%A9dure-d'installation))
2. **Un second Proxmox** : Un deuxième hyperviseur à été mis à notre disposition, l'installation est la même que lors du laboratoire 1 (voir le lien ci dessus).
3. **Repositories** : Lorsque nous installons proxmox, l’installateur configure le système d’exploitation pour utiliser les repositories payant de proxmox. Il est possible de modifier cela pour avoir les mises à jour de sécurité proxmox sans devoir payer le support ; il suffit d’utiliser les repositories ad-hoc.
Pour ce faire, nous avons dus nous connecter en cli à chacun de vos proxmox , puis :
   - Supprimer le contenu du dossier /etc/apt/sources.list.d/*
   - Remplacer le contenu du fichier /etc/apt/sources.list avec le contenu ci-dessous: 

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
Depuis le jump nous nous sommes connecté au GUI de nos deux hyperviseurs proxmox

Nous avons créé trois bridges sur chaqu'un Proxmox :
- **Le Bridge SAN** : 
   - Avec l'ip 10.250.1.11 et .211
   - Lié à l'interface physique connectée au réseau _san_
   - Avec un MTU à 9000

Remarque : Pour trouver l'interface correspondante au bon réseau il faut regarder dans l'onglet hardware des hyperviseurs de `hyp-01.lssystem.be` et comparer les adresses MAC : 

![Capture d'écran 2024-11-04 012548](https://github.com/user-attachments/assets/c7ad617b-8a76-436e-b26a-58e9505635bc)

![Capture d'écran 2024-11-04 012542](https://github.com/user-attachments/assets/cadc3b5f-f834-40e0-ac40-3ec84e5fab32)



- **Bridge Migration** : Adressez-le pour le réseau de migration.

- **Bridge LAN** : Activez les VLANs sans lui assigner d'IP.

![Capture d’écran 2024-11-03 234014](https://github.com/user-attachments/assets/e6439082-39d6-4733-83a0-d2f122018c74)

![Capture d’écran 2024-11-03 234056](https://github.com/user-attachments/assets/0bac94c3-bf37-4701-9049-b9a0c6d891bb)

![Capture d’écran 2024-11-03 234137](https://github.com/user-attachments/assets/575a8b1c-8927-4278-aeeb-3cab0827c786)

2. **Création du Cluster** :
   - Sur le premier hyperviseur, créez un cluster (Datacenter > Cluster > Create Cluster).
   - Utilisez les informations de jointure pour intégrer le second hyperviseur au cluster.
   - Configurez le réseau de migration pour les transferts de machines.


![Capture d’écran 2024-11-03 235145](https://github.com/user-attachments/assets/f689291c-85e4-410c-ae04-94563bfb217c)


3. **Configuration du SAN** :
   - Créez un espace de stockage iSCSI (Datacenter > Storage > Add > iSCSI) avec le portail à l'adresse IP 10.250.1.1.
   - Configurez un LVM partagé sur ce disque iSCSI pour une meilleure gestion des ressources de stockage.

![Capture d’écran 2024-11-03 235439](https://github.com/user-attachments/assets/53929043-dc95-4e99-999a-591908d031b2)

![Capture d’écran 2024-11-03 235624](https://github.com/user-attachments/assets/f6987e02-a942-4e2d-8fea-22a86d38abef)


#### Validation
- **Test de Ping** : Assurez-vous que les machines du cluster peuvent se pinger.
- **Migration de VMs** : Déplacez une VM vers le second hyperviseur et vérifiez sa connectivité.
- **Vérification de communication** : Les VMs doivent pouvoir communiquer après migration.

