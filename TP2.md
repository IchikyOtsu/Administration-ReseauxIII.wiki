Voici un résumé du laboratoire sur le clustering et le SAN pour le wiki GitHub. Je peux aussi créer des images d'illustration si nécessaire.

---

### Labo 2 : Clustering et SAN

#### Introduction
Dans ce laboratoire, nous configurons un cluster composé de deux serveurs Proxmox pour assurer la haute disponibilité, la répartition de charge et la scalabilité. Ce cluster inclut un système de stockage en réseau (SAN) afin de permettre un partage de stockage entre hyperviseurs.

#### Préparation
1. **Prérequis** : Assurez-vous d’avoir au moins deux machines Debian et un second Proxmox installé sur une VM. (voir [TP 1](https://github.com/IchikyOtsu/Administration-ReseauxIII/wiki/Documentation-de-la-proc%C3%A9dure-d'installation))
2. **Configuration du réseau** :
   - **Bridge Management** : Attribuez une interface dédiée au management.
   - **Bridge LAN** : Ajoutez une interface pour la connexion au LAN.
   - **MTU** : Configurez une MTU de 9000 pour améliorer la performance réseau.

#### Étapes de Configuration

1. **Configuration réseau** :
   - Créez trois bridges sur chaque Proxmox :
     - **Bridge SAN** : Utilisez l’adresse 10.250.1.11 pour le réseau SAN.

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

