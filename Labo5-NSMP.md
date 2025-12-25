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

<img width="1086" height="486" alt="Capture d&#39;écran 2025-12-25 143211" src="https://github.com/user-attachments/assets/e5d50b9b-97b2-42d3-885f-08d6c92bd69e" />

### Configuration de l'interface web et galères de débogage

Après avoir tout installé côté serveur, normalement tu passes par l'interface web (`http://10.24.0.x/install`) pour finaliser. En théorie, c'est simple. En pratique... 

#### Premier plantage : la guerre des fuseaux horaires

Dès qu'on tente la connexion à la base de données, l'assistant nous bloque avec une erreur bien claire : **"Time between this server and the mysql database is off"**.

<img width="479" height="700" alt="Capture d&#39;écran 2025-12-24 215819" src="https://github.com/user-attachments/assets/5e0cc5af-0d5d-436a-bf57-57697c9977b0" />

> Erreur bloquante de synchronisation temporelle entre PHP et MySQL.

Le problème ? PHP et MySQL ne sont pas sur la même heure. Pour LibreNMS, qui gère des logs et des alertes en temps réel, c'est rédhibitoire.

**Solution :** On force le fuseau horaire sur Europe/Brussels pour tout le système :

```bash
sudo timedatectl set-timezone Europe/Brussels
```

<img width="575" height="38" alt="Capture d&#39;écran 2025-12-24 220022" src="https://github.com/user-attachments/assets/05deedb7-2408-444f-a664-598c70983db9" />

> Correction du fuseau horaire système sur Europe/Brussels.


Un redémarrage plus tard, l'erreur disparaît.

#### Deuxième écueil : le fichier .env fantôme

**Prochaine étape :** créer l'utilisateur admin. Ça plante encore, avec des `Access denied for user 'librenms'@'localhost'`. Pire, quand on tente de lancer le script manuellement, `adduser.php: command not found`.

<img width="696" height="388" alt="Capture d&#39;écran 2025-12-24 222001" src="https://github.com/user-attachments/assets/544064f1-63d0-4314-8752-4fcac9e9c7ba" />

> Échec de la connexion à la base de données dû à l'absence de fichier d'environnement.

On creuse un peu. Le souci vient d'un fichier qui devrait exister mais n'existe pas : **`.env`**. Sans lui, LibreNMS essaie de se connecter à la base sans mot de passe, évidemment ça rate.

* **Correction :** Il faut créer ce fichier à partir du modèle fourni :

```bash
cd /opt/librenms
sudo cp .env.example .env
sudo chown librenms:librenms .env
```
<img width="509" height="43" alt="Capture d&#39;écran 2025-12-24 222317" src="https://github.com/user-attachments/assets/855b3a15-160b-436c-80e3-5c261bd06322" />

> Génération manuelle du fichier .env pour définir les accès SGBD.

#### Enfin, ça marche

Avec le `.env` en place, l'installateur web peut enfin écrire dedans. La connexion à MariaDB passe, et l'écran de création d'admin s'affiche sans erreur.
On crée le compte `admin`, et là, victoire : on accède au tableau de bord principal.

Ces deux problèmes (fuseau horaire et fichier .env manquant) sont classiques dans les installations LibreNMS. Les résoudre manuellement fait partie du jeu quand on veut comprendre comment l'outil fonctionne vraiment en dessous.

<img width="722" height="764" alt="Capture d&#39;écran 2025-12-24 221212" src="https://github.com/user-attachments/assets/9e07cc49-7c22-4efc-b751-44c1f91e069e" />

> Succès de la connexion : Accès à la création du compte administrateur.

