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


# 2 synthèse sur les concept lié à SNMP

## MIB et OID 

### a. L'OID (Object Identifier) : L'adresse GPS

L'OID est une suite de chiffres séparés par des points (ex: `1.3.6.1.4.1...`).

* **L'analogie à comprendre :** j'magine une  bibliothèque. Chaque livre a une cote unique. L'OID, c'est cette cote.
* **La structure :** C'est une hiérarchie (un arbre).
* `1` (ISO)
* `.3` (Org)
* `.6` (DoD)
* `.1` (Internet)
* ... jusqu'à arriver à la feuille de l'arbre qui est la donnée précise (ex: "Température CPU").


* **Dans le Labo :** Quand LibreNMS interroge pfSense, il n'envoie pas la question "Quelle est ta charge CPU ?". Il envoie "Donne-moi la valeur de `.1.3.6.1.4.1.12325.1.1.2.1.1`".

### b. La MIB (Management Information Base) : Le Dictionnaire

La MIB est la base de données ou un fichier texte.

* **Le rôle :** C'est le traducteur. Sans MIB, l'humain ne voit que des suites de chiffres incompréhensibles. La MIB dit : "Attention, l'OID `1.3.6...` correspond au texte 'Utilisation Mémoire'".

il y en a 2 types : 

* **Standard vs Propriétaire :**
* *Standard (RFC1213) :* Tout le monde les a (ex: Trafic réseau, Uptime). C'est pour ça que mes serveurs Windows et Linux affichent tous les deux le trafic réseau sans réglage spécial.
* *Propriétaire (Vendor specific) :* Cisco, HP ou Microsoft créent leurs propres branches dans l'arbre pour leurs fonctionnalités uniques.


* **Dans le Labo :** LibreNMS contient des milliers de fichiers MIB. Quand j'ai ajouté "Windows Server", LibreNMS a chargé les MIBs Microsoft pour savoir comment lire les données spécifiques à Windows.

### c. SNMP (Le transporteur)

C'est le protocole qui fait circuler ces infos.

* **Get :** Le serveur demande une info précise (LibreNMS demande à pfSense).
* **Walk :** Le serveur demande "Donne-moi tout ce que tu as dans cette branche de l'arbre" (c'est ce qui se passe lors de la découverte/Discovery).
* **Trap :** L'équipement crie "Alerte !" sans qu'on lui ait rien demandé (Push).

## community et l'authentification

### Qu'est-ce qu'une "Community String" SNMP ?

La Community String est un "**"Mot de passe partagé"**" ou un **"Identifiant utilisateur"**.

**1. Le concept de base**
Quand LibreNMS (le Manager) envoie une question à ton pfSense (l'Agent) du type *"Combien de trafic passe sur le port WAN ?"*, il doit prouver qu'il a le droit de poser la question.
Il inclut donc ce mot de passe (la Community String) dans sa requête.

* Si le pfSense voit que le mot de passe est bon (ex: "public"), il répond.
* Si le mot de passe est mauvais, il ignore silencieusement la requête.

**2. Les types d'accès (RO vs RW)**
On distingue deux types de droits associés à cette chaîne :

* **Read-Only (RO) :** C'est ce que nous avons utilisé. Cela permet de *lire* les statistiques (CPU, RAM, Trafic) mais pas de modifier la configuration de l'équipement. C'est le standard pour le monitoring.
* **Read-Write (RW) :** Cela permettrait à LibreNMS de *modifier* la configuration du routeur (ex: éteindre une interface). C'est très dangereux et rarement utilisé en sécurité moderne.

**3. Le problème de "Public"**
"public" est la chaîne par défaut sur presque tous les équipements du monde. C'est l'équivalent de laisser le mot de passe "admin" ou "1234".
C'est pour ça que sur Windows, j'ai configurer la sécurité pour n'accepter que l'IP du serveur LibreNMS. Comme le mot de passe "public" est connu de tous, n'importe qui d'autre sur le réseau aurait pu interroger ton serveur.

**4. La faille de sécurité (Clear Text)**

La Community String circule **en clair** sur le réseau.
Si un pirate lance un logiciel comme Wireshark sur le réseau, il peut voir passer le mot "public" dans les paquets et s'en servir pour cartographier tout le réseau. C'est pour cela que SNMPv3 a été inventé (pour chiffrer cette information).

## Les bénéfices d'SNMPv3


Dans ce laboratoire, nous avons délibérément utilisé la version **SNMPv2c**. Bien que cette version ait apporté des améliorations majeures en termes de performances par rapport à la v1 (notamment grâce à la commande `GetBulkRequest` qui permet de récupérer de grands volumes de données en une seule transaction), elle conserve une faille de sécurité critique inhérente à sa conception.

**1. Les limites de la version 2c (Utilisée dans le Lab)**
La sécurité de SNMPv2c repose exclusivement sur la "Community String" (ex: `public`). Comme observé lors de l'analyse théorique, cette chaîne agit comme un mot de passe qui circule **en clair (Plain Text)** sur le réseau.
Cette vulnérabilité expose l'infrastructure à deux risques majeurs :

* **Sniffing :** Un attaquant peut lire les données de monitoring et cartographier le réseau.
* **Spoofing :** Une fois la communauté interceptée, un attaquant peut interroger les équipements à notre place, voire modifier leur configuration si la communauté est en mode écriture (Read-Write).

**2. Les bénéfices apportés par SNMPv3**
Pour répondre aux exigences de sécurité des réseaux modernes, SNMPv3 introduit le modèle de sécurité basé sur l'utilisateur (USM - User-based Security Model). Ses bénéfices reposent sur trois piliers (souvent résumés par le niveau de sécurité `AuthPriv`) :

* **Authentification (Authentication) :**
Contrairement à la communauté partagée de la v2c, la v3 vérifie l'identité de l'émetteur via un couple Nom d'utilisateur / Mot de passe. Des algorithmes de hachage (MD5 ou SHA) assurent que le mot de passe ne circule jamais en clair.
* **Confidentialité (Privacy/Encryption) :**
C'est l'apport majeur de la v3. Le contenu des paquets (Payload) est chiffré à l'aide d'algorithmes robustes (DES, 3DES ou AES). Même en cas de capture de trafic, les données restent inintelligibles pour un tiers.
* **Intégrité et Anti-Rejeu (EngineID) :**
Le protocole garantit que le message n'a pas été altéré durant le transit et utilise des mécanismes (EngineID et Timestamps) pour empêcher qu'un attaquant ne capture un paquet valide pour le renvoyer plus tard afin de tromper le système.

Si SNMPv2c reste pertinent pour des réseaux locaux isolés et sécurisés (LAN) en raison de sa simplicité de mise en œuvre et de sa faible consommation CPU, **SNMPv3** est impératif dès que le monitoring traverse des réseaux non sûrs (WAN, Internet) ou pour des environnements exigeant une conformité de sécurité stricte (Zero Trust).

## SNMP Traps

Dans notre configuration LibreNMS, nous avons mis en place un mécanisme de **Polling** (scrutation) : le serveur interroge les agents à intervalles réguliers (toutes les 5 minutes via le Cron) pour récupérer des métriques. Bien que robuste, cette méthode présente une latence : une panne survenant entre deux cycles de polling ne sera détectée qu'au cycle suivant.

C'est ici qu'interviennent les **SNMP Traps**.

**1. Définition et Fonctionnement**
Contrairement au Polling où l'initiative vient du serveur (mode "Pull"), un Trap est un message non sollicité envoyé par l'agent vers le serveur (mode "Push").
Lorsqu'un événement spécifique survient sur l'équipement (ex: rupture d'un lien fibre optique, surchauffe CPU, redémarrage inopiné), l'agent génère immédiatement un paquet SNMP vers le serveur de supervision (généralement sur le port UDP 162).

**2. Avantages et Inconvénients**

* **Instantanéité :** C'est le bénéfice majeur. L'administrateur est alerté à la seconde où l'incident se produit, sans attendre les 5 minutes du prochain scan.
* **Fiabilité (UDP) :** Les Traps étant envoyés en UDP, l'agent n'a aucune garantie que le serveur a bien reçu le message. Si le réseau est saturé au moment de la panne, l'alerte peut être perdue ("Fire and Forget").

**3. Application dans le Laboratoire**
Lors de la configuration du service SNMP sur le pare-feu **pfSense**, nous avons noté la présence de l'option *"Enable SNMP Traps"*. Activer cette option aurait permis au pare-feu d'envoyer proactivement des alertes de sécurité (tentatives d'intrusion) ou d'état (failover d'interface) à LibreNMS, complétant ainsi les graphiques de trafic obtenus par polling.

---

## Bibliographie:

Ces liens consitituent les sources utilisé pour comprendre les conceptes demandés et/ou utilisés durant ce labo5

- [SNMP installation](https://docs.librenms.org/Installation/Install-LibreNMS/)
- [SNMP configuration](https://docs.librenms.org/Support/SNMP-Configuration-Examples/)
- [SNMP concept](https://www.paessler.com/it-explained/snmp)
- [OID et MIB](https://www.paessler.com/it-explained/snmp-mibs-and-oids-an-overview)
- [Community et authentification](https://www.paessler.com/fr/it-explained/what-is-an-snmp-community-string)
- [les avantages d'SNMPv3](https://www.auvik.com/franklyit/blog/difference-between-snmp-v2-v3/)
- [SNMP Trap](https://www.solarwinds.com/resources/it-glossary/snmp-traps)

---

### Memtions IA

Pour la réalisation de ce Labo l'utilisation de l'IA à été solicité. Il est facile de suivre les instruction de la docuementation il suffit de lire, copier les commandes, les coller sur le terminal et attendre.. Et ensuite ça ne fonctionne pas comme prévue. Par chance LibreNms forunit des commandes de trouble shoot pour savoir là où ça coince et il est facile après de vérifier ce qu'il manque. Par contre là où c'est plus compliqué c'est quand il faut aller lire des logs, devoir lire des centaines de lignes et aller chercher là où c'est écrit **Fail**, c'est un peu chiant.. 

- Alors j'utilise l'IA dans ces cas là. Copier coller les logs les entré dans une IA et lui demande de trouver l'erreure, de la lire et de lui demander ce qu'il faut faire (ce qui est souvent écrit juste en dessous de l'erreure).

- L'IA à également été utilisé pour la correction orthographique de ce wiki. On sait effectivement écrire mais la solution IA pour la correction est bien plus rapide. Ce que j'aurais pu faire aussi c'est écrire dans word, il est équipé d'un correcteur orthographique intégré mais..ça m'aurait demandé du temps en plus..

- Pour comprendre certains concepte je lui ai également demandé de me simplifié les explications, souvent utilisé au début du labo. On ne comprend qu'en faisant des erreures, du drill et de la pratique.


---

## Membres du groupe :

   - DIALLO Alhssanesanée (Hassan-Mumu) 
   - ARENS Benjamin (Toruke)
   - MAYALA-LUNEKO Loyde (Loyde07)
   - BOUZIANI Rajae (RajaeBou)
