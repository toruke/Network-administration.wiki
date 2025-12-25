# 1. Mise en place de l'infrastructure de base

## Contexte et choix initiaux

Pour ce lab, on a déployé LibreNMS sur une VM Proxmox. Le choix de la distribution s'est porté sur **Ubuntu Server 24.04 LTS** - c'est compatible avec les consignes, stable, et bien documenté par l'équipe LibreNMS.

On a évité Docker pour cette fois, préférant une installation classique par paquets. Ça permet de mieux comprendre comment tout s'articule. La stack technique retenue est du LEMP standard :

- **Nginx** comme serveur web (plus léger qu'Apache pour notre cas)
- **MariaDB** pour la base de données (stocke tout l'inventaire, les alertes, les logs)
- **PHP 8.3** avec php-fpm pour l'interface web
- Plus les outils spécifiques au monitoring : SNMP, RRDTool pour les graphiques, Python 3...

## Installation pas à pas

### Préparation du système

D'abord, mise à jour des paquets et installation de toutes les dépendances :

```bash
apt update
apt install acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-json php-mbstring php-mysql php-snmp php-xml php-zip rrdtool snmp snmpd whois unzip python3-pymysql python3-dotenv python3-redis python3-setuptools python3-systemd python3-pip
```

Les outils critiques sont là : SNMP pour communiquer avec les équipements, RRDTool pour stocker les métriques, Git pour récupérer le code source.

### Création de l'utilisateur dédié

Sécurité oblige, on crée un utilisateur spécifique pour l'application :

```bash
useradd librenms -d /opt/librenms -M -r -s /bin/bash
```

### Récupération de LibreNMS

On prend la version la plus récente directement depuis GitHub :

```bash
cd /opt
git clone https://github.com/librenms/librenms.git
```

### Configuration de la base MariaDB

Côté base de données, quelques commandes SQL pour tout préparer :

```sql
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
FLUSH PRIVILEGES;
```

Petite optimisation ajoutée : `innodb_file_per_table=1` dans `/etc/mysql/mariadb.conf.d/50-server.cnf` pour de meilleures performances.

### Mise en place de Nginx

Pour l'interface web, on utilise la configuration fournie par LibreNMS :

```bash
cp /opt/librenms/librenms.conf /etc/nginx/conf.d/librenms.conf
```

On modifie le `server_name` pour pointer sur l'IP de notre serveur (10.24.0.x), et on supprime le site par défaut :

```bash
rm /etc/nginx/sites-enabled/default
```

Puis redémarrage des services :

```bash
systemctl restart nginx
systemctl restart php8.3-fpm
```

### Gestion des permissions

C'est souvent là que ça coince. Il faut donner les bons droits sur les dossiers de logs et de stockage :

```bash
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
chown -R librenms:librenms /opt/librenms
```

À ce stade, la stack LEMP complète est opérationnelle. On peut vérifier que tout est bien en place : Ubuntu 24.04, Nginx actif, PHP 8.3 fonctionnel. La base est prête pour la suite de la configuration.