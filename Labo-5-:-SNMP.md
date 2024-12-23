# Groupe 11  
- **Delcroix Brice**  
- **Istas Loan**  
- **Delcorte Maxime**  

# Prérequis
Pour pouvoir effectuer ce laboratoire, il est nécessaire de disposer d'une infrastructure Proxmox fonctionnelle. Nous utiliserons le cluster de deux Proxmox configuré dans les laboratoires précédents.

# Objectif du labo
L'objectif de ce laboratoire est de mettre en place un système de monitoring dans notre infrastructure. Pour cela, nous allons installer un serveur **LibreNMS** et y ajouter des hôtes à surveiller.

# Informations importantes
Nous utilisons un VPN que nous avons relié au firewall de notre infrastructure, ce qui nous offre certaines facilités. Dans ce wiki, plusieurs méthodes seront parfois expliquées pour atteindre un même résultat, en fonction du nombre de couches que vous utilisez pour accéder à vos VMs.

# Installer Ubuntu Server
Pour installer LibreNMS, il nous faut d'abord un support. Nous allons utiliser **Ubuntu Server**. Téléchargez une image officielle depuis le site d'Ubuntu. Nous avons choisi la version **24.04.1 LTS**.

![UbuntuLTS](https://github.com/user-attachments/assets/114388d8-cdd4-48a2-9c4a-e3a049121dd6)

Une fois l'image téléchargée, importez-la dans un disque de votre Proxmox. Placez-la dans le disque contenant également les autres ISOs comme Debian, Windows, etc.

![uploadISO](https://github.com/user-attachments/assets/1f2d8be5-7c74-451a-a615-440597f34348)

Si vous ne pouvez pas télécharger directement l'image sur votre PC, utilisez le bouton **Download from URL** et saisissez l'URL de l'ISO d'Ubuntu Server :  
`https://releases.ubuntu.com/24.04.1/ubuntu-24.04.1-live-server-amd64.iso`

Ensuite, créez une VM et installez l'OS comme pour Debian dans le TP1. Nous avons configuré l'interface réseau en **DHCP** sur notre VLAN 111, car notre serveur Windows configuré dans le TP3 fournit un service DHCP.

**Points importants lors de l'installation :**
- Configurez correctement la zone géographique.  
- Sélectionnez un clavier adapté.  
- Assurez-vous que le serveur Ubuntu soit connecté à Internet.  

Ces étapes sont similaires à celles d'une installation Debian, à l'exception de l'adressage IP, qui ici est configuré automatiquement.  

**N'oubliez pas :** Connectez la VM au bridge LAN approprié avec le bon tag VLAN.  


# Installation de LibreNMS
Cette partie est en grande partie tirée de la [documentation officielle](https://docs.librenms.org/Installation/Install-LibreNMS/#prepare-linux-server). Sachez qu'il existe plusieurs façons d'installer et de déployer LibreNMS. Ici, nous vous montrons comment l'installer sur une VM Ubuntu Server directement.

## Installer les paquets requis
### Mise à jour du système
Mettez votre Ubuntu Server à jour pour éviter tout problème de dépendances. Il est conseillé de passer en **super utilisateur** car la majorité des actions suivantes nécessitent des permissions élevées. Exécutez la commande suivante pour basculer en mode super utilisateur :  
```bash
sudo su
```

Ensuite, mettez à jour votre système :  
```bash
apt update && apt upgrade -y
```

- **`apt update`** : Met à jour la liste des paquets disponibles et leurs versions à partir des dépôts configurés.  
- **`apt upgrade -y`** : Met à jour tous les paquets installés vers leurs versions les plus récentes disponibles dans les dépôts, en acceptant automatiquement les confirmations.

### Installation des dépendances
Installez tous les paquets nécessaires avec cette commande :  
```bash
apt install acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-json php-mbstring php-mysql php-snmp php-xml php-zip rrdtool snmp snmpd unzip python3-command-runner python3-pymysql python3-dotenv python3-redis python3-setuptools python3-psutil python3-systemd python3-pip whois traceroute
```

## Ajouter un utilisateur LibreNMS
Créez un utilisateur dédié à LibreNMS :  
```bash
useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
```

## Télécharger LibreNMS
Clonez le dépôt officiel LibreNMS dans le répertoire `/opt` :  
```bash
cd /opt
git clone https://github.com/librenms/librenms.git
```

## Définir les autorisations
Définissez les permissions nécessaires :  
```bash
chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```

## Installer les dépendances PHP
Passez à l'utilisateur `librenms` et installez les dépendances PHP :  
```bash
su - librenms
./scripts/composer_wrapper.php install --no-dev
exit
```

## Définir le fuseau horaire
Modifiez les fichiers de configuration PHP pour définir le fuseau horaire :  
Remplacez :  
```bash
vi /etc/php/8.3/fpm/php.ini
vi /etc/php/8.3/cli/php.ini
```

Par :  
```bash
nano /etc/php/8.3/fpm/php.ini
nano /etc/php/8.3/cli/php.ini
```

Recherchez la ligne suivante :  
```php
date.timezone = Europe/Paris
```

Ensuite, définissez la timezone du système :  
```bash
timedatectl set-timezone Europe/Paris
```

## Configurer MariaDB
Éditez le fichier de configuration MariaDB :  
```bash
nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

Ajoutez dans la section `[mysqld]` :  
```ini
innodb_file_per_table=1
lower_case_table_names=0
```

Redémarrez MariaDB :  
```bash
systemctl enable mariadb
systemctl restart mariadb
```

Dans le client MariaDB :  
```sql
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
exit
```
*Remplacez `password` par un mot de passe sécurisé.*

## Configurer PHP-FPM
Créez une configuration spécifique pour LibreNMS :  
```bash
cp /etc/php/8.3/fpm/pool.d/www.conf /etc/php/8.3/fpm/pool.d/librenms.conf
nano /etc/php/8.3/fpm/pool.d/librenms.conf
```

Modifiez les valeurs suivantes :  
```ini
[librenms]
user = librenms
group = librenms
listen = /run/php-fpm-librenms.sock
```

## Configurer le serveur Web
Ajoutez une configuration pour NGINX :  
```bash
nano /etc/nginx/conf.d/librenms.conf
```

Ajoutez :  
```nginx
server {
 listen      80;
 server_name librenms.example.com;
 root        /opt/librenms/html;
 index       index.php;

 charset utf-8;
 gzip on;
 gzip_types text/css application/javascript text/javascript application/x-javascript image/svg+xml text/plain text/xsd text/xsl text/xml image/x-icon;
 location / {
  try_files $uri $uri/ /index.php?$query_string;
 }
 location ~ [^/]\.php(/|$) {
  fastcgi_pass unix:/run/php-fpm-librenms.sock;
  fastcgi_split_path_info ^(.+\.php)(/.+)$;
  include fastcgi.conf;
 }
 location ~ /\.(?!well-known).* {
  deny all;
 }
}
```

Redémarrez les services :  
```bash
rm /etc/nginx/sites-enabled/default /etc/nginx/sites-available/default
systemctl restart nginx
systemctl restart php8.3-fpm
```

## Activer l'auto-complétion pour `lnms`
```bash
ln -s /opt/librenms/lnms /usr/bin/lnms
cp /opt/librenms/misc/lnms-completion.bash /etc/bash_completion.d/
```

## Configurer SNMP
```bash
cp /opt/librenms/snmpd.conf.example /etc/snmp/snmpd.conf
nano /etc/snmp/snmpd.conf
```

Remplacez `RANDOMSTRINGGOESHERE` par une chaîne communautaire personnalisée.  
```bash
curl -o /usr/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro
chmod +x /usr/bin/distro
systemctl enable snmpd
systemctl restart snmpd
```

## Activer le scheduler
```bash
cp /opt/librenms/dist/librenms-scheduler.service /opt/librenms/dist/librenms-scheduler.timer /etc/systemd/system/

systemctl enable librenms-scheduler.timer
systemctl start librenms-scheduler.timer
```

# Accéder à LibreNMS

Une fois toutes les configurations effectuées, vous pouvez accéder à l'interface graphique de LibreNMS. Pour cela, connectez-vous à une VM dans le même réseau que votre serveur Ubuntu et entrez l'adresse IP de la machine qui héberge LibreNMS dans votre navigateur. Vous obtiendrez un écran permettant de configurer votre premier compte :

![Capture d'écran 2024-12-15 153705](https://github.com/user-attachments/assets/608c96c3-d5f9-4cb1-8753-e5568c3aa779)

## Configuration initiale
Sur la deuxième page, entrez le nom d'utilisateur et le mot de passe que vous avez définis lors de la configuration de MariaDB :  

![Capture d'écran 2024-12-15 153818](https://github.com/user-attachments/assets/cb59a72c-6b17-4c43-80dd-b520f73a510f)

Cliquez sur **Check Credentials** et ensuite sur **Build Database** :  

![Capture d'écran 2024-12-15 153826](https://github.com/user-attachments/assets/6b4a3661-91b2-46b1-a0dd-2ff330d22172)  
![Capture d'écran 2024-12-15 153844](https://github.com/user-attachments/assets/37c645fb-eb95-4c21-bb5e-425ae6e246a3)

## Création d'un utilisateur administrateur
Créez l'utilisateur **Admin** avec un nom, un mot de passe et un email de votre choix :  

![Capture d'écran 2024-12-15 153953](https://github.com/user-attachments/assets/5213ec6b-73e1-4c3d-9cf6-3e5aa6c02b15)

Continuez et terminez l'installation :  

![Capture d'écran 2024-12-15 154104](https://github.com/user-attachments/assets/85019293-8ec6-4884-b589-ba1926e3023d)  
![Capture d'écran 2024-12-15 154109](https://github.com/user-attachments/assets/018c5292-4810-4e50-800b-f63a2499ca70)

Vous arriverez sur la page de connexion. Connectez-vous avec les identifiants de l'utilisateur que vous venez de créer :  

![Capture d'écran 2024-12-15 154124](https://github.com/user-attachments/assets/46658c12-f1ea-4939-910d-d58af2398b01)

# Potentiels problèmes
Il est possible de rencontrer des erreurs lors de la première connexion. Voici quelques solutions :

### Erreur générale
Appuyez sur le bouton **Attempt to automatically fix** pour tenter une résolution automatique :

![Capture d'écran 2024-12-15 154306](https://github.com/user-attachments/assets/4727400f-c061-4930-b1a7-a0b71fa2cfb8)  
![Capture d'écran 2024-12-15 154252](https://github.com/user-attachments/assets/97814c59-a994-442d-9a13-aa913eb938b7)

Si cela ne fonctionne pas, vérifiez :  
- Que vous avez bien exécuté `apt update` et `apt upgrade`.  
- Lancez la commande suivante :  

```bash
php artisan migrate --force
```

### Erreur "Daily"
Pour résoudre l'erreur **Daily**, exécutez la commande suivante sur votre serveur Ubuntu :  

![Capture d'écran 2024-12-16 161609](https://github.com/user-attachments/assets/338ce5a1-343f-41b6-a8b5-0c8bbb773b3a)

```bash
/opt/librenms/daily.sh
```

![dailyres](https://github.com/user-attachments/assets/dd5983d7-7042-49e7-a70f-1872a29aa5ba)

# Utilisation de LibreNMS

Une fois LibreNMS installé, vous pouvez ajouter vos deux serveurs **Proxmox** comme hôtes à surveiller via SNMP en suivant les étapes suivantes :

## Configurer SNMP sur vos serveurs Proxmox
Connectez-vous à chaque serveur Proxmox et installez SNMP :  
```bash
apt update
apt install snmp snmpd
```

Modifiez le fichier de configuration SNMP :  
```bash
nano /etc/snmp/snmpd.conf
```

Apportez les modifications suivantes :  
1. Changez la communauté par défaut `public` pour une chaîne plus sécurisée, par exemple :  
   ```plaintext
   rocommunity proxmoxCommunityString
   ```
2. Activez l'accès depuis le réseau où se trouve le serveur LibreNMS :  
   ```plaintext
   agentAddress udp:161
   ```

Redémarrez SNMP :  
```bash
systemctl enable snmpd
systemctl restart snmpd
```

Testez la connectivité SNMP depuis votre serveur LibreNMS ou Proxmox :  
```bash
snmpwalk -v2c -c proxmoxCommunityString <IP_DE_PROXMOX>
```

## Ajouter les serveurs Proxmox dans LibreNMS
Dans l'interface de LibreNMS :  
1. Allez dans **Devices > Add Device**.  
2. Remplissez les informations suivantes :  
   - **Hostname** : Adresse IP ou nom DNS du serveur Proxmox.  
   - **SNMP Version** : Sélectionnez `SNMPv2c`.  
   - **Community** : Entrez la chaîne configurée (`proxmoxCommunityString`).  
3. Cliquez sur **Add Device**.  

**Répétez cette opération pour le second serveur Proxmox.**

# Exploration de l'interface LibreNMS

Dans **LibreNMS**, en cliquant sur **Device > All Devices**, vous verrez la liste de vos appareils surveillés :  

![image](https://github.com/user-attachments/assets/32791e31-2c3c-4ae8-b48b-a31ac36873fe)

Si toutes les informations ne s'affichent pas immédiatement, vous pouvez explorer davantage en cliquant sur un appareil, puis sur les trois points en haut à droite pour accéder à l'interface de capture :  

![image](https://github.com/user-attachments/assets/69c2c7c0-d580-4af0-bfcc-05837f1d11a8)  
![image](https://github.com/user-attachments/assets/ca4301cd-4c8f-47f8-adb3-542f5882539f)

## Fonctions de capture dans LibreNMS
Les options de capture permettent de diagnostiquer d'éventuels problèmes :  

### 1. **Discovery**  
- **But** : Diagnostiquer les appareils non détectés ou incomplets.  
- **Utilisation** : Vérifie la phase de découverte d'un appareil.  

### 2. **Poller**  
- **But** : Diagnostiquer les problèmes de collecte de métriques (CPU, mémoire, etc.).  
- **Utilisation** : Affiche les données collectées par LibreNMS.  

### 3. **SNMP**  
- **But** : Vérifier les requêtes et réponses SNMP.  
- **Utilisation** : Diagnostique les problèmes de communication SNMP.  

### 4. **Alerts**  
- **But** : Diagnostiquer les problèmes liés aux alertes.  
- **Utilisation** : Vérifie la génération et l'envoi des alertes.  

# Ressources

- **PDF du labo 5**  
- **[[Documentation LibreNMS installation](https://docs.librenms.org/Installation/Install-LibreNMS/#cron-job)](https://docs.librenms.org/Installation/Install-LibreNMS/#cron-job)** : utilisée pour la partie installation.  
- **Utilisation de l'IA générative** : pour la correction orthographique et la mise en forme en Markdown.  
- **Vidéo YouTube** : [[Tutoriel installation LibreNMS](https://youtu.be/6re__YCrkKY?si=CckBkv5wzqcWKAnF)](https://youtu.be/6re__YCrkKY?si=CckBkv5wzqcWKAnF)  
