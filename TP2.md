Voici un résumé du laboratoire sur le clustering et le SAN pour le wiki GitHub. Je peux aussi créer des images d'illustration si nécessaire.

---

### Labo 2 : Clustering et SAN

#### Introduction
Dans ce laboratoire, nous configurons un cluster composé de deux serveurs Proxmox pour assurer la haute disponibilité, la répartition de charge et la scalabilité. Ce cluster inclut un système de stockage en réseau (SAN) afin de permettre un partage de stockage entre hyperviseurs.

#### Préparation
1. **Prérequis** : Assurez-vous d’avoir au moins deux machines Debian et un second Proxmox installé sur une VM.
2. **Configuration du réseau** :
   - **Bridge Management** : Attribuez une interface dédiée au management.
   - **Bridge LAN** : Ajoutez une interface pour la connexion au LAN.
   - **MTU** : Configurez une MTU de 9000 pour améliorer la performance réseau.

#### Étapes de Configuration

1. **Configuration réseau** :
   - Créez trois bridges sur chaque Proxmox :
     - **Bridge SAN** : Utilisez l’adresse 10.250.HYPID.X pour le réseau SAN.
     - **Bridge Migration** : Adressez-le pour le réseau de migration.
     - **Bridge LAN** : Activez les VLANs sans lui assigner d'IP.

2. **Création du Cluster** :
   - Sur le premier hyperviseur, créez un cluster (Datacenter > Cluster > Create Cluster).
   - Utilisez les informations de jointure pour intégrer le second hyperviseur au cluster.
   - Configurez le réseau de migration pour les transferts de machines.

3. **Configuration du SAN** :
   - Créez un espace de stockage iSCSI (Datacenter > Storage > Add > iSCSI) avec le portail à l'adresse IP 10.250.HYPID.1.
   - Configurez un LVM partagé sur ce disque iSCSI pour une meilleure gestion des ressources de stockage.

#### Validation
- **Test de Ping** : Assurez-vous que les machines du cluster peuvent se pinger.
- **Migration de VMs** : Déplacez une VM vers le second hyperviseur et vérifiez sa connectivité.
- **Vérification de communication** : Les VMs doivent pouvoir communiquer après migration.

