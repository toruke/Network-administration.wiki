# Rapport de Labo 3 : Déploiement d'une Infrastructure Active Directory

## 1. Introduction et Objectifs
<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>
L'objectif de ce laboratoire est de déployer un contrôleur de domaine Windows (Active Directory) dans un environnement virtualisé. Cette infrastructure permet de centraliser la gestion des identités (utilisateurs) et des machines du réseau.
Nous avons mis en place deux machines virtuelles :

* **SRV-AD-01 :** Le Contrôleur de Domaine (DC).
* **WIN-CLT-01 :** Une station de travail membre du domaine.
</details>

---

## 2. Préparation de l'Environnement (Proxmox)
<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>
Avant d'installer les machines, il était nécessaire de préparer le stockage et le réseau de l'hyperviseur pour accueillir des images lourdes (Windows).

### 2.1. Gestion du Stockage (Nettoyage ZFS)

* **Action :** Suppression du volume ZFS existant sur les disques locaux et création d'un stockage de type "Directory".
* **Pourquoi ?** Le laboratoire nécessite le stockage d'images ISO volumineuses (Windows Server). Le stockage ZFS par défaut réservait les disques pour des volumes logiques, empêchant le stockage simple de fichiers ISO .


* **Procédure :**
1. Sélection du nœud > Disks > ZFS > Destroy.
2. Disks > Directory > Create : Nouveau stockage nommé `ISOs`.
3. Activation du contenu "ISO image".

### 2.2. Téléchargement des ISOs et Pilotes

* **Action :** Téléchargement de `Windows_Server_2025.iso` et `virtio-win.iso`.
* **Pourquoi ?** Proxmox utilise KVM. Windows ne possède pas nativement les pilotes pour le matériel virtuel performant (VirtIO) utilisé par KVM. Il est impératif d'avoir le CD de pilotes `virtio-win` .

<img width="1851" height="632" alt="image" src="https://github.com/user-attachments/assets/af906c7d-3e10-4502-8362-c5e92dc26b03" />
</details>

---

## 3. Installation du Serveur (SRV-AD-01)
<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>
### 3.1. Configuration de la VM

* 
**Ressources :** 2 vCPU, 4 Go RAM, Disque 50 Go (Max autorisé ).


* **Stockage Disque :** Bus `VirtIO Block` pour la performance.
* **Réseau :** Bridge `vmNet` (lié au pare-feu pfSense).
* **L'Astuce Technique :** Ajout d'un **second lecteur CD** dans le matériel (`Hardware`).
* Lecteur 1 : ISO d'installation Windows.
* Lecteur 2 : ISO des pilotes VirtIO.

<img width="1542" height="629" alt="image" src="https://github.com/user-attachments/assets/ac13c85b-9b62-4d19-b59d-f61b65fe8707" />


### 3.2. Installation de l'OS et des Pilotes

Lors de l'installation, Windows ne détecte aucun disque dur.

* **Action :** Charger le pilote (`Load Driver`) depuis le CD VirtIO (`amd64\2k22`).
* **Post-Installation :** Installation du paquet `virtio-win-guest-tools` pour activer la carte réseau et optimiser la gestion de la souris/RAM.

### 3.3. Configuration IP Statique

Un serveur, surtout un contrôleur de domaine, **ne doit jamais changer d'adresse IP**.

* **IP :** `10.24.0.99` (Exemple)
* **Masque :** `/24`
* **Passerelle :** `10.24.0.254` (pfSense)
* **DNS :** `127.0.0.1` (Une fois AD installé, le serveur s'interroge lui-même).
> au début mettre 1.1.1.1 puis une fois l'AD configurer et fonctionnel mettre 127.0.0.1 
</details>

---

## 4. Promotion du Contrôleur de Domaine (AD DS)
<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>
### 4.1. Installation des Rôles

Via le "Server Manager", installation des rôles :

* **Active Directory Domain Services (AD DS) :** Le cœur du système.
* 
**DNS :** Indispensable, car AD repose entièrement sur les noms de domaine.


* **DHCP :** Pour distribuer des IP aux futurs clients.

### 4.2. Promotion (DCPromo)

* **Type de déploiement :** "Add a new forest" (Nouvelle forêt).
* **Nom de domaine racine :** `ad.group24.ephec.be` (Exemple).
* **Niveau fonctionnel :** Windows Server 2025.

<img width="1365" height="539" alt="image" src="https://github.com/user-attachments/assets/58b3a6a6-e723-42d1-b998-913d0ff78c15" />
</details>

---

## 5. Structuration de l'Annuaire (OU, Users, Groups)
<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>
L'organisation par défaut de Microsoft (conteneurs `Users`, `Computers`) ne permet pas d'appliquer des stratégies de groupe (GPO) efficacement.

### 5.1. Création des Unités Organisationnelles (OU)

Nous avons créé une structure propre  :

* `OU=group4` (Racine)
* `OU=Users`
* `OU=Groups`
* `OU=Computers`



### 5.2. Peuplement

* **Utilisateur :** Création d'un compte nominatif (`prenom.nom`).
* **Groupe :** Création du groupe Global `Students`.
* **Stratégie AGDLP :** Bien que simple ici, nous avons suivi la logique de mettre les Utilisateurs (A) dans un Groupe Global (G).

<img width="1019" height="722" alt="image" src="https://github.com/user-attachments/assets/125fc3a3-5707-4dc9-ae0f-a2239d43d56d" />
</details>

---

## 6. Jonction du Client au Domaine
<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>
### 6.1. Pré-requis DNS (Point Critique)

Pour que le client trouve le domaine, il doit interroger le bon serveur DNS.

* **Action :** Configuration de la carte réseau du client avec **DNS Préféré = IP du Serveur AD = 10.24.0.99**.

### 6.2. Jonction

* **Action :** Propriétés Système > Modifier > Membre du domaine.
* **Vérification :** Le compte ordinateur apparaît dans l'AD. Nous l'avons déplacé dans l'OU `Computers` créée précédemment.


<img width="1140" height="753" alt="image" src="https://github.com/user-attachments/assets/42b2f457-1898-4dfa-b93a-c639b8231e6d" />
</details>

---

## 7. Gestion par GPO (Group Policy Objects)
<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>
Les GPO permettent d'appliquer des configurations de masse de manière centralisée.

### 7.1. Configuration NTP (Temps)

* **Objectif :** Le protocole d'authentification Kerberos ne tolère pas plus de 5 minutes de décalage.
* **GPO :** `Computer Configuration > ... > Windows Time Service`. Le client se synchronise sur le DC (PDC Emulator).
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/5413955c-baf7-4748-8472-820a9f04eb4d" />
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/e949b7d0-7916-4e30-93ac-455f1ffc62ae" />
<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/48dbb2f7-8a0d-4a49-a97d-186ee195a7a6" />

allez dans Policies -> Administrative Templates: .... -> System -> Windows Time Service -> Time Providers 

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/62fbfd00-8be8-425d-8cd4-61b312e34720" />

double click sur Configure Windows NTP Client

<img width="auto" height="auto" alt="image" src="https://github.com/user-attachments/assets/c5ac2ef7-f713-4152-986c-0750cdc27afb" />


### 7.2. Politique de Mot de Passe 

1. Va dans : **Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy**.
2. Vérifie que **Password must meet complexity requirements** est sur **Enabled**.
3. (Optionnel) Tu peux ajuster **Minimum password length** si tu veux.

### 7.3. Autoriser le RDP pour les étudiants 
C'est l'étape la plus importante. Par défaut, seuls les Admins ont le droit au RDP. On va forcer l'ajout du groupe "Students" dans le groupe local "Remote Desktop Users" des PC.

1. ON Va dans : **Computer Configuration > Policies > Windows Settings > Security Settings > Restricted Groups**.
2. Clic droit dans la zone vide à droite > **Add Group...**.
3. Clique sur **Browse** et tape `Remote Desktop Users` (c'est un groupe intégré). Fais "Check Names" et OK.
4. Une fenêtre s'ouvre avec deux listes. Regarde celle du bas : **"Members of this group"**.
5. Clique sur **Add...** à côté de cette liste.
6. Cherche le groupe **Students** (celui qu'on a créé dans l'AD). Valide.
* *Cela signifie : "Sur tous les PC, ajoute le groupe Students dans le groupe local des utilisateurs autorisés au bureau à distance".*

<img width="1066" height="817" alt="image" src="https://github.com/user-attachments/assets/8aaac224-0f89-4a97-a18e-dffeb153875c" />

### 7.4. Appliquer
Sur ton **Client Windows (WIN-CLT-01)**, ouvre un CMD en admin et tape :
`gpupdate /force`
Redémarre le client pour être sûr que tout s'applique.
</details>

---

## 8 Réponses aux Questions Théoriques
<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>

Voici les réponses basées sur le fichier `Active Directory.pdf` que tu as fourni, pour compléter ton rapport.

**1. Que signifie l'acronyme "FSMO" ? Explique brièvement.**

  **Signification :** Flexible Single Master Operations.


  * **Concept :** Active Directory fonctionne généralement en mode "multi-maître" (tous les DC peuvent écrire). Cependant, pour éviter des conflits critiques, 5 rôles spécifiques sont "mono-maître" : un seul DC à la fois gère ces tâches (comme la gestion du schéma ou l'unicité des identifiants RID) .



**2. Qu'est-ce qu'une GPO ? À quoi cela sert-il ?**

 
  **Définition :** Group Policy Object (Objet de Stratégie de Groupe).



  **Utilité :** C'est un ensemble de règles de configuration qui permet de gérer de manière centralisée le comportement, la sécurité et l'environnement des utilisateurs et des ordinateurs du domaine (ex: forcer un fond d'écran, déployer des scripts, gérer les mots de passe).



**3. Groupes de Sécurité vs Distribution et Portée (Scope)**

 
  Différence:


    * **Groupe de Sécurité :** Utilisé pour attribuer des droits d'accès (permissions) sur des ressources (fichiers, imprimantes).
    * **Groupe de Distribution :** Utilisé uniquement pour les listes de diffusion d'emails (ex: Exchange), ne gère pas de sécurité.



  Portées (Scopes)  :


    * **Domaine Local (Domain Local) :** Utilisé pour donner des droits sur une ressource locale. Peut contenir des membres de toute la forêt.
    * **Global :** Utilisé pour regrouper des utilisateurs ayant un rôle similaire dans le même domaine.
    * **Universel :** Peut contenir des membres de toute la forêt et donner des droits partout, mais génère plus de trafic de réplication.
</details>

---

## 9. Troubleshooting (Problèmes rencontrés et Solutions)
<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>

Cette section détaille les obstacles techniques rencontrés durant le labo et leur résolution.

### Problème 1 : Impossible de télécharger les ISOs sur l'Hyperviseur

* **Symptôme :** Erreur `Connection timed out` ou `Network unreachable` lors du "Download from URL".
* **Cause :** Le pare-feu pfSense (configuré au Labo 1) bloquait le trafic sortant du réseau de Management (MGM), ou le NAT (Traduction d'adresse) n'était pas configuré pour ce sous-réseau.
* **Solution :**
1. Passage du NAT en mode **Hybrid**.
2. Ajout d'une règle de mapping NAT pour le réseau `172.31.80.0/24`.
3. Vérification des règles de pare-feu sur l'interface MGM.



### Problème 2 : VM Windows bloquée sur "No bootable device"

* **Symptôme :** Écran noir avec "Start boot option" au démarrage de la VM.
* **Cause :**
1. L'ISO de Windows n'était pas monté (seul l'ISO de drivers l'était).
2. L'ordre de boot priorisait le disque dur (vide) avant le CD-ROM.


* **Solution :** Téléchargement de l'ISO correct (`Windows_Server_2025.iso`), montage dans le lecteur CD, et modification du "Boot Order" dans les options de la VM pour mettre le CD en premier.

### Problème 3 : Pas de réseau après installation de Windows

* **Symptôme :** Icône réseau avec un globe barré ou absence de carte réseau.
* **Cause :** Les pilotes `VirtIO` pour la carte réseau Ethernet n'étaient pas installés. De plus, la VM était connectée au mauvais Bridge (`migration` au lieu de `vmNet`).
* **Solution :**
1. Installation des `virtio-win-guest-tools`.
2. Changement du bridge réseau dans Proxmox vers `vmNet`.



### Problème 4 : Impossible de supprimer/déplacer une OU

* **Symptôme :** Message "You do not have sufficient privileges to delete...".
* **Cause :** Protection par défaut d'Active Directory ("Protect object from accidental deletion").
* **Solution :** Activer l'affichage "Advanced Features" dans ADUC, aller dans les propriétés de l'OU (onglet Object), et décocher la protection.
</details>

---

## 10. Conclusion
<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>

Ce laboratoire a permis de valider la chaîne complète de mise en place d'un environnement Microsoft : de la couche physique virtuelle (Proxmox/VirtIO) à la couche logique (DNS/AD) et la gestion (GPO). La séparation des rôles et la structuration hiérarchique (OU) sont des compétences clés acquises pour l'administration système.

</details>

----

## Membres du groupe :

   - DIALLO Alhssanesanée (Hassan-Mumu) 
   - ARENS Benjamin (Toruke)
   - MAYALA-LUNEKO Loyde (Loyde07)
   - BOUZIANI Rajae (RajaeBou)
