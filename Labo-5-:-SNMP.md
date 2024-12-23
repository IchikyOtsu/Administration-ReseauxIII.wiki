# Groupe 11  
* Delcroix Brice  
* Istas Loan  
* Delcorte Maxime  


Nous avons installé un Ubuntu 24.04  
Upload de l'image Ubuntu sur notre Proxmox afin d'en faire une Machine Virtuelle Ubuntu Server.  
lancer notre LibreNMS

# Prérequis
Pour pouvoir faire ce laboratoire il faut une infrastructure Promox fonctionnelle. Nous allons utiliser le cluster de deux Proxmox configuré dans les labos précédents. 

# Objectif du labo
Nous allons mettre en place du monitoring dans notre infrastructure, pour cela nous allons installer un server LibreNMS et y ajouter des hôtes à monitorer.

# Informations importantes
Nous utilisons un VPN que nous avons relié au firewall de notre intrastructure ce qui nous permet quelques facilités, dans ce wiki seront parfois expliqué plusieurs manière d'arriver au même résultat en fonction du nombres de couches que vous utilisez pour accèder à vos VMs. 

# LibreNMS
# Installer Ubuntu Server
Afin d'installer LibreNMS, il nous faut d'abord un support, nous allons utiliser ubuntu server pour cela il nous faut chercher une image sur le site officiel et télécharger. Nous avons pris la version 24.04.1 LTS. 

![UbuntuLTS](https://github.com/user-attachments/assets/114388d8-cdd4-48a2-9c4a-e3a049121dd6)

Une fois téléchargée on peux l'importer dans un disque dans notre proxmox. Nous le mettons dans le disque ou se trouve également les ISO, debian, windows, etc...

![uploadISO](https://github.com/user-attachments/assets/1f2d8be5-7c74-451a-a615-440597f34348)

Si vous ne pouvez pas le télécharger directement sur votre pc, utilisez le bouton Download from URL et utilisez une l'url de l'iso Ubuntu server : `https://releases.ubuntu.com/24.04.1/ubuntu-24.04.1-live-server-amd64.iso`

Ensuite créez une VM et installer l'OS comme pour les debian du TP1, nous l'avons mis en DHCP dans notre vlan 111 car notre Windows server configuré en TP3 nous donne accès à un serveur DHCP. 

Il faut bien configurer la zone, prendre un bon clavier et faire en sorte que le ubuntu soient connecté à internet. Rien qui ne différe de l'installation des debian à part pour la partie adressage qui se fera automatiquement. 

Connectez bien la vm au bridge lan avec le bon tag vlan. 

# Installation de Libre NMS
Cette partie est presque entièrement tirée de la [documentation](https://docs.librenms.org/Installation/Install-LibreNMS/#prepare-linux-server), sachez qu'il existe plusieurs manière d'installer et de déployer Libre NMS, ici voilà un cas ou on vous montre comment l'installer sur une VM ubuntu server directement.

## Installer les paquets requis
Tout d'abord mettez votre Ubuntu Server à jour, c'est impératif sans quoi vous aurez des problèmes de dépendances plus tard. Avant toute chose il est conseillé de vous mettre en super utilisateur car la presque totalité des actions qui vont suivre demandent des permissions, en conséquence tout les commandes si dessous seront sans le sudo. `sudo su`

```
apt update && apt upgrade -y
```

On Met à jour la liste des paquets disponibles et leurs versions à partir des dépôts configurés et Met à jour tous les paquets installés vers leurs versions les plus récentes disponibles dans les dépôts. `-y` Accepte automatiquement toutes les confirmations demandées pendant le processus.

```
apt install acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-json php-mbstring php-mysql php-snmp php-xml php-zip rrdtool snmp snmpd unzip python3-command-runner python3-pymysql python3-dotenv python3-redis python3-setuptools python3-psutil python3-systemd python3-pip whois traceroute
```
On installe toutes les dépendances nécéssaires à l'installation de LibreNMS

## Ajouter un utilisateur librenms
```
useradd librenms -d /opt/librenms -M -r -s "$(which bash)"
```
## Télécharger LibreNMS

```
cd /opt
git clone https://github.com/librenms/librenms.git
```

## Définir les autorisations
```
chown -R librenms:librenms /opt/librenms
chmod 771 /opt/librenms
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
```

## Installer les dépendances de PHP
```
su - librenms
./scripts/composer_wrapper.php install --no-dev
exit
```

## Définir le fuseau horaire

Vous devez modifier le fuseau horaire, la documentation vous propose vi pour éditer les textes, trouvant cet édiateur complexe ou n'étant simplement pas habitué nous avons remplacé les commandes : 

```
vi /etc/php/8.3/fpm/php.ini
vi /etc/php/8.3/cli/php.ini
```
PAR : 
```
nano /etc/php/8.3/fpm/php.ini
nano /etc/php/8.3/cli/php.ini
```

A vous de choisir ce qui vous plait le plus pour le reste du wiki nous utiliserons nano.

Ensuite, Recherchez la ligne `date.timezone` et définissez le fuseau horaire approprié, par exemple :

```
date.timezone = Europe/Paris
```

Après ça sauvegardez et définissez la timezone du système : `timedatectl set-timezone Europe/Paris`

## Configurer MariaDB
```
nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

Dans la section [mysqld] ajouter :
```
innodb_file_per_table=1
lower_case_table_names=0
```

Ensuite redémarrez MariaDB
```
systemctl enable mariadb
systemctl restart mariadb
```

Démarrez le client MariaDB
```
mysql -u root
```

Dans la console de MariaDB tapez ces commandes : 
```
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
exit
```

Changez évidemment `password `par quelque chose plus sécurisé.

## Configure PHP-FPM
```
cp /etc/php/8.3/fpm/pool.d/www.conf /etc/php/8.3/fpm/pool.d/librenms.conf
nano /etc/php/8.3/fpm/pool.d/librenms.conf
```
Remplacez `[www]` par `[librenms]` :
```
[librenms]
```

Changer l'`utilisateur` et le `groupe` en `librenms`:
```
user = librenms
group = librenms
```
Changez `listen` pour un chemin unique qui doit correspondre à la configuration de votre serveur web (`fastcgi_pass` pour NGINX et `SetHandler` pour Apache) :
```
listen = /run/php-fpm-librenms.sock
```

## Configurer le serveur Web
``````

``````



# Ressources : 

 - PFD du labos 5