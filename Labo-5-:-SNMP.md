# Groupe 11  
* Delcroix Brice  
* Istas Loan  
* Delcorte Maxime  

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
```
nano /etc/nginx/conf.d/librenms.conf
```

Ajoutez cette configuration : 
```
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

Restart des services : 
```
rm /etc/nginx/sites-enabled/default /etc/nginx/sites-available/default
systemctl restart nginx
systemctl restart php8.3-fpm
```
## Activer l'achèvement de la commande lnms

Cette fonctionnalité vous permet d'utiliser la tabulation pour compléter les commandes lnms comme vous le feriez pour des commandes linux normales.
```
ln -s /opt/librenms/lnms /usr/bin/lnms
cp /opt/librenms/misc/lnms-completion.bash /etc/bash_completion.d/
```

## Configurer snmpd
```
cp /opt/librenms/snmpd.conf.example /etc/snmp/snmpd.conf
nano /etc/snmp/snmpd.conf
```
Modifiez le texte qui indique `RANDOMSTRINGGOESHERE` et définissez votre propre chaîne communautaire.
```
curl -o /usr/bin/distro https://raw.githubusercontent.com/librenms/librenms-agent/master/snmp/distro
chmod +x /usr/bin/distro
systemctl enable snmpd
systemctl restart snmpd
```

## Activer le scheduler
```
cp /opt/librenms/dist/librenms-scheduler.service /opt/librenms/dist/librenms-scheduler.timer /etc/systemd/system/

systemctl enable librenms-scheduler.timer
systemctl start librenms-scheduler.timer
```

# Accèder à LibreNMS
Une fois toutes les configurations faites, pour accèder à l'interface graphique, j'accède à une VM dans le même réseau que mon ubuntu server et je tappe l'ip de la machine qui contient LibreNMS. On obtient un écran qui nous permettra de setup notre premier compte. 

![Capture d'écran 2024-12-15 153705](https://github.com/user-attachments/assets/608c96c3-d5f9-4cb1-8753-e5568c3aa779)


Sur la deuxième page, indiquez le user et mot de passe indiquez lors de la configuration de MariaDB un peu plus haut.

![Capture d'écran 2024-12-15 153818](https://github.com/user-attachments/assets/cb59a72c-6b17-4c43-80dd-b520f73a510f)

Appuyez sur `check credential` et build `database` : 

![Capture d'écran 2024-12-15 153826](https://github.com/user-attachments/assets/6b4a3661-91b2-46b1-a0dd-2ff330d22172)
![Capture d'écran 2024-12-15 153844](https://github.com/user-attachments/assets/37c645fb-eb95-4c21-bb5e-425ae6e246a3)

Creez l'user Admin  avec un nom, un mot de passe, un email que vous désirez. 

![Capture d'écran 2024-12-15 153953](https://github.com/user-attachments/assets/5213ec6b-73e1-4c3d-9cf6-3e5aa6c02b15)

Continuez et finissez l'installation : 

![Capture d'écran 2024-12-15 154104](https://github.com/user-attachments/assets/85019293-8ec6-4884-b589-ba1926e3023d)

![Capture d'écran 2024-12-15 154109](https://github.com/user-attachments/assets/018c5292-4810-4e50-800b-f63a2499ca70)

Vous arrivez maintenant sur la page de login, connectez vous : 
![Capture d'écran 2024-12-15 154124](https://github.com/user-attachments/assets/46658c12-f1ea-4939-910d-d58af2398b01)

# Potentiels problèmes : 
Il est tout à fait possible que vous aillez des erreurs lors de votre première arrivée, premièrement tentez le bouton `Attempt to automatically fix`

![Capture d'écran 2024-12-15 154306](https://github.com/user-attachments/assets/4727400f-c061-4930-b1a7-a0b71fa2cfb8)
![Capture d'écran 2024-12-15 154252](https://github.com/user-attachments/assets/97814c59-a994-442d-9a13-aa913eb938b7)

Si cela ne fonctionne pas vérifiez que : 
* Vous avez bien effectué un apt update et upgrade 
* Faite cette commande : ![image](https://github.com/user-attachments/assets/032145a3-f44e-4788-9f1e-81b5278a6af3)

## Erreur Daily 
Pour cette erreur : 
![Capture d'écran 2024-12-16 161609](https://github.com/user-attachments/assets/8725f606-f24b-4fac-862e-2deaf48feb3d)

Faite cette commande dans votre serveur ubuntu : 

![dailyres](https://github.com/user-attachments/assets/dd5983d7-7042-49e7-a70f-1872a29aa5ba)

# Utilisation de LibreNMS
Une fois que vous avez terminé l'installation de LibreNMS, vous pouvez ajouter vos deux serveurs **Proxmox** comme hôtes à monitorer via SNMP en suivant ces étapes :

## Configurer SNMP sur vos serveurs Proxmox

Connectez-vous à chaque serveur Proxmox et exécutez :
```bash
apt update
apt install snmp snmpd
```

Modifiez le fichier de configuration SNMP : 
```bash
nano /etc/snmp/snmpd.conf
```

Recherchez et modifiez les lignes suivantes :
- Changez la communauté par défaut (`public`) pour une chaîne plus sécurisée, comme `proxmoxCommunityString` :
```plaintext
rocommunity proxmoxCommunityString
```

- Activez l'accès depuis le réseau où se trouve le serveur LibreNMS :
```plaintext
agentAddress udp:161
```
Redémarrez le service SNMP après les modifications :
```bash
systemctl enable snmpd
systemctl restart snmpd
```

![Capture d'écran 2024-12-15 161546](https://github.com/user-attachments/assets/128a30f4-4b8a-41b4-b6ea-4a202384ec51)
![Capture d'écran 2024-12-15 161601](https://github.com/user-attachments/assets/760b496b-e951-409b-9b2f-fb0d4fb78f24)


**Vérifiez la connectivité SNMP** :
Depuis votre serveur LibreNMS ou votre Proxmox, testez l'accès SNMP :
```bash
snmpwalk -v2c -c proxmoxCommunityString <IP_DE_PROXMOX>
```

![Capture d'écran 2024-12-16 160817](https://github.com/user-attachments/assets/24dddff3-8b2a-4ab2-948e-562b6339ca5f)


## Ajouter les serveurs Proxmox dans LibreNMS
Une fois SNMP configuré sur vos serveurs Proxmox :

Ouvrez votre navigateur et accédez à votre interface LibreNMS.

- **Ajoutez un nouvel hôte** :
     1. Dans le menu, allez dans **Devices** > **Add Device**.
     2. Remplissez les champs requis :
        - **Hostname** : l’adresse IP ou le nom DNS de votre serveur Proxmox.
        - **SNMP Version** : choisissez `SNMPv2c`.
        - **Community** : entrez la communauté que vous avez configurée.
     3. Cliquez sur **Add Device**.

   - **Répétez l’opération pour le second serveur Proxmox.**

![image](https://github.com/user-attachments/assets/c1d58fe4-1464-4124-b06d-f487f422c1f9)
![image](https://github.com/user-attachments/assets/7f8eb6a3-2463-4125-9b74-04b831f7223a)












# Ressources : 

 - PFD du labos 5