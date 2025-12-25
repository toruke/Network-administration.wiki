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

## 2. Mise en route du moteur de polling et débuggage

Une fois l'interface web opérationnelle, le vrai travail commence : activer le "poller". C'est lui qui va régulièrement interroger tous les équipements via SNMP pour récolter les données et alimenter les graphiques.

### Premier choix technique : Cron ou Systemd ?

LibreNMS propose deux méthodes pour gérer le polling :

1. **Le service Dispatcher (Systemd)** : méthode moderne, le processus reste en mémoire
2. **Le Cron classique** : la méthode éprouvée, qui lance le script toutes les minutes

On a d'abord testé avec le service Dispatcher. Problème : le service était actif, mais aucune donnée n'arrivait dans les fichiers RRD. Les graphiques restaient vides.

<img width="706" height="242" alt="Capture d&#39;écran 2025-12-25 013652" src="https://github.com/user-attachments/assets/dd2f0a3e-8f6d-44d4-989b-59901c489a0e" />

> Échec du démarrage du service LibreNMS Scheduler via Systemd.

**Décision prise :** On bascule sur **Cron**. C'est plus facile à déboguer dans notre environnement. On va utiliser le **wrapper Python** (`poller-wrapper.py`) qui est plus performant grâce au multi-threading que l'ancien wrapper PHP.

### Mise en place du fichier Cron

Le fichier `/etc/cron.d/librenms` n'existait pas par défaut. On le crée manuellement avec cette configuration :

* Découverte des nouveaux équipements toutes les 6 heures
* Polling toutes les 5 minutes avec 16 threads
* Tâches de maintenance quotidiennes

**Commande pour générer le fichier :**

```bash
sudo bash -c 'cat << EOF > /etc/cron.d/librenms
33   */6  * * * librenms    /opt/librenms/cronic /opt/librenms/discovery-wrapper.py 1
*/5  * * * * librenms    /opt/librenms/discovery.php -h new >> /dev/null 2>&1
*/5  * * * * librenms    /opt/librenms/cronic /opt/librenms/poller-wrapper.py 16
15   0    * * * librenms    /opt/librenms/daily.sh >> /dev/null 2>&1
* * * * * librenms    /opt/librenms/alerts.php >> /dev/null 2>&1
*/5  * * * * librenms    /opt/librenms/poll-billing.php >> /dev/null 2>&1
01   * * * * librenms    /opt/librenms/billing-calculate.php >> /dev/null 2>&1
*/5  * * * * librenms    /opt/librenms/check-services.php >> /dev/null 2>&1
EOF'
```

### Le plantage inattendu : le fichier config manquant

Avec Cron activé, nouvelle erreur dans les logs : `Array to string conversion`. Le poller n'arrive pas à communiquer avec les équipements, il interprète mal la communauté SNMP "public".

On creuse et on découvre le problème : le fichier de configuration principal `/opt/librenms/config.php`... n'existe pas ! LibreNMS tournait sur une configuration fantôme instable.

<img width="704" height="201" alt="Capture d&#39;écran 2025-12-25 015723" src="https://github.com/user-attachments/assets/4a36791a-eee6-4e74-b58a-e89a432cd536" />

> Preuve de l'absence du fichier config.php (seul le .default est présent).

**Solution :** On recrée le fichier depuis le modèle officiel :

```bash
cp /opt/librenms/config.php.default /opt/librenms/config.php
```

Puis on édite pour corriger le format de la communauté SNMP. Dans le fichier, on s'assure d'avoir :
```php
$config['snmp']['community'] = array("public");
```

<img width="716" height="764" alt="Capture d&#39;écran 2025-12-25 015833" src="https://github.com/user-attachments/assets/4e9580b6-3a99-497d-91d2-1b95b917045d" />

> Restauration et correction manuelle du fichier de configuration.

### Dernier réglage : les permissions

Après toutes ces manipulations manuelles (et les `sudo` qui vont avec), certains fichiers ont changé de propriétaire. Il faut remettre les droits en ordre pour que l'utilisateur `librenms` puisse écrire les graphiques :

```bash
chown -R librenms:librenms /opt/librenms
chmod -R 775 /opt/librenms/rrd /opt/librenms/logs
```

### Validation finale

Un test manuel du wrapper confirme que tout fonctionne : les 5 équipements (localhost, Windows Server, pfSense, et les deux nœuds Proxmox) sont interrogés en moins de 4 secondes.

<img width="1090" height="194" alt="Capture d&#39;écran 2025-12-25 122434" src="https://github.com/user-attachments/assets/ee41025b-203d-4ca3-a382-5e814e623acc" />

> Succès du test manuel de polling sur l'ensemble du parc.

Résultat : l'outil de validation (`validate.php`) passe au vert, et les premiers graphiques de trafic réseau apparaissent dans le tableau de bord. Le monitoring est enfin actif.


`
sudo -u librenms /opt/librenms/validate.php 
`

<img width="842" height="736" alt="image" src="https://github.com/user-attachments/assets/d162d599-6e92-401b-b69b-35af1ded6a42" />

> On voit que l'outil de troubleshooting passe tout les tests, il n'y a pas d’erreurs


---

C'est parfait ! Ces captures d'écran sont exactement ce qu'il faut pour la partie "Configuration". Elles prouvent que tu as non seulement ajouté l'équipement, mais que tu as aussi sécurisé la configuration (en restreignant les IP sur Windows par exemple).

Voici la **Partie 3 Complète et Finale**, avec tes nouvelles images insérées aux bons endroits et les légendes adaptées.

---

## 3. Intégration des équipements dans le monitoring

Le serveur LibreNMS est prêt, mais il reste la partie la plus intéressante : configurer les équipements pour qu'ils acceptent de répondre aux requêtes de monitoring. Chaque système a sa méthode, parfois simple, parfois un peu technique.

### Les hyperviseurs Proxmox

Proxmox tourne sur Debian, donc l'approche est classique. On installe le paquet `snmpd` via `apt`, mais la configuration par défaut n'écoute que sur localhost. Il faut modifier `/etc/snmp/snmpd.conf` pour qu'il écoute sur toutes les interfaces (`udp:161`) avec la communauté `public`. Un redémarrage du service plus tard, on peut ajouter l'hôte dans LibreNMS via son adresse IP.

### Le pare-feu pfSense

Sur pfSense, c'est plus simple : tout passe par l'interface web. Dans **Services > SNMP**, on active le service, on définit le port 161 et la communauté `public`.

<img width="1097" height="695" alt="Capture d&#39;écran 2025-12-24 234009" src="https://github.com/user-attachments/assets/cd809789-3e1b-4853-aff6-d822583083a7" />

> Activation du démon SNMP et définition de la communauté sur pfSense.

Là où c'est intéressant, c'est qu'on peut sélectionner précisément quels modules activer :
- MibII pour les bases réseaux
- Host Resources pour le CPU et la mémoire
- PF pour les stats du pare-feu
- Netgraph pour les connexions

<img width="1081" height="539" alt="Capture d&#39;écran 2025-12-24 234139" src="https://github.com/user-attachments/assets/6d2a46c4-fa0d-4070-aefb-d268e338c110" />

> Sélection des modules SNMP et liaison aux interfaces réseaux.

On lie aussi le service à l'interface LAN seulement, puisque notre serveur LibreNMS est sur ce réseau.

Une fois validé, LibreNMS commence immédiatement à remonter le trafic, la charge CPU et l'utilisation mémoire du pare-feu.

<img width="890" height="427" alt="Capture d&#39;écran 2025-12-25 005640" src="https://github.com/user-attachments/assets/da5b90a9-c343-4f26-80f1-c1230a6e7498" />

> Dashboard pfSense dans LibreNMS : Trafic réseau et charge système.

### Le serveur Windows 2025

Windows, c'est toujours un cas particulier. SNMP n'est pas installé par défaut - c'est une "Fonctionnalité" qu'il faut ajouter via le Server Manager.

<img width="1019" height="776" alt="Capture d&#39;écran 2025-12-24 232524" src="https://github.com/user-attachments/assets/aa735258-47dd-45ae-92f4-75a0e8c9f0fd" />

> Ajout de la fonctionnalité SNMP Service via le Server Manager.

Une fois installé, la configuration se fait dans `services.msc`. Dans les propriétés du **SNMP Service**, onglet **Security**, on fait deux choses importantes :

1. On ajoute la communauté `public` en **READ ONLY** (évidemment pas en écriture)
2. On restreint l'accès : seulement l'IP du serveur LibreNMS (`10.24.0.98`) et localhost

<img width="1169" height="605" alt="Capture d&#39;écran 2025-12-24 233006" src="https://github.com/user-attachments/assets/56333a73-2391-481a-a3d2-0bcab26a0f99" />

> Configuration de la communauté et restriction d'accès par IP (Allow List).

Cette dernière étape est cruciale pour la sécurité. Ça évite que n'importe qui sur le réseau puisse interroger le serveur Windows.

Après un redémarrage du service (via PowerShell : `Restart-Service SNMP`), le serveur apparaît en ligne dans LibreNMS. On obtient enfin la supervision complète : CPU, mémoire, trafic réseau, tout y est.

<img width="911" height="399" alt="Capture d&#39;écran 2025-12-25 120432" src="https://github.com/user-attachments/assets/8d9aa545-458c-4854-97eb-8872895bec63" />

> Supervision active du Windows Server 2025 (CPU, Mémoire, Trafic).

Chaque type d'équipement a ainsi été intégré avec sa propre méthode, mais le résultat est le même : une vue centralisée de l'état de toute l'infrastructure.

<img width="1382" height="620" alt="Capture d&#39;écran 2025-12-25 160329" src="https://github.com/user-attachments/assets/836b4fdd-b57d-4685-8386-11b35a33df37" />

> tout les devices ont été ajouté selon les méthodes listé plus tot, on les voit alors ici dans cette liste qui regroupes tout les serveur de l'infra

<img width="1398" height="773" alt="Capture d&#39;écran 2025-12-25 141600" src="https://github.com/user-attachments/assets/dd5c3266-bc42-4996-b2fb-5d7c6aa3e366" />

> Tableau de bord opérationnel affichant le trafic réseau en temps réel.

