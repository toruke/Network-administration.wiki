# LABO-1
## Schéma de l'infrastructure réseau
<img width="1158" height="879" alt="image" src="https://github.com/user-attachments/assets/82f61a22-6152-4172-b2d9-9b3850fd58ee" />
​

## Introduction

---

<details> <summary>Cliquez pour afficher/masquer le contenu</summary>
Afin de commencer ce TP, on va se connecter au site sur le réseau de l'école via cette adresse :
https://hyp-01.lab.ephec-ti.be/
​

Le mot de passe initial (Test1234!) a été modifié pour un autre, choisi en groupe.
​

<img width="auto" height="auto" alt="Screenshot From 2025-09-29 15-46-34" src="https://github.com/user-attachments/assets/129d73d7-74b2-460c-8c75-c4b7f6f22640" />
Afin de débuter l'installation de pfSense, on commence par allumer la VM fwns2401 sur hyp-2401
(cette machine virtuelle deviendra notre firewall).
​

<img width="auto" height="auto" alt="Screenshot From 2025-09-29 15-46-48" src="https://github.com/user-attachments/assets/457630a5-36c8-48de-95fc-871c13514b6d" />
On choisit l'interface stuWan comme WAN (interface reliée au réseau de l'école).
L'adresse MAC se trouve dans l’onglet Hardware :
​

<img width="auto" height="auto" alt="Pasted image 20251012130320" src="https://github.com/user-attachments/assets/d440193a-de1e-4545-896f-71cccdb81cf1" /> </details>


### Installation de pfSense

---

<details> <summary>Cliquez pour afficher/masquer le contenu</summary>
Maintenant, il faut configurer le firewall : on va donc installer pfSense sur la machine fwns2401.
On va dans la console et on voit cet écran :
​

<img width="auto" height="auto" alt="Pasted image 20251012130839" src="https://github.com/user-attachments/assets/7b090de4-efbc-4fec-8deb-1f3cec3035a7" />
Ici, on utilise la WAN (stuWan).
Ensuite, il faut configurer l'adresse IP, pour cela on va dans DHCP (client) :
​

<img width="auto" height="auto" alt="Pasted image 20251012131422" src="https://github.com/user-attachments/assets/162a7232-0ed9-4110-a1d4-6ecbdccb39ce" />
Puis dans IP, on met l'adresse 172.31.90.24/24 et 172.31.90.254 pour le DNS et la gateway.
​

<img width="auto" height="auto" alt="Pasted image 20251012140156" src="https://github.com/user-attachments/assets/304350d9-54b1-4993-83cb-63d989bd937d" />
Il n'est pas nécessaire de configurer la LAN ici, donc on pourra configurer pfSense depuis un ordinateur plus tard.
Après, il faut accepter toutes les étapes pour installer pfSense ; ensuite on se retrouve dans un terminal où il faut configurer les noms comme ci-dessous :
​

<img width="auto" height="auto" alt="Pasted image 20251012152158" src="https://github.com/user-attachments/assets/1b7588aa-a652-48a2-9eab-4555d230cee4" />
Ensuite, nous devons mettre une adresse IP sur chaque interface :
​

<img width="auto" height="auto" alt="Pasted image 20251012162229" src="https://github.com/user-attachments/assets/362fec6a-1e85-4c49-9d0b-58f2cbe8e96d" />
Dans le labo, on nous demande de mettre les différentes adresses IP pour le WAN et le LAN :
​

<img width="auto" height="auto" alt="Pasted image 20251012162422" src="https://github.com/user-attachments/assets/cce8ca82-7b99-4842-a063-eaafaefa04e0" />
ATTENTION : ne pas activer le DHCP.
​

<img width="auto" height="auto" alt="Pasted image 20251012162506" src="https://github.com/user-attachments/assets/0b88c1b3-2e1d-4c63-8f87-0cfec5f8975b" />
Donner l’IP 172.31.80.2GID/24 à l’interface LAN.
​

</details>

### Configuration des VLAN

---

<details><summary>Cliquez pour afficher/masquer le contenu</summary>
On se connecte ensuite à l’adresse RDP donnée :

193.190.65.82:33895
​

Pour modifier les VLAN et la configuration de pfSense, on va sur la machine de gestion (Mgm),
puis on ouvre un navigateur et on tape l’adresse de pfSense, ici 172.31.80.224 :
​

<img width="auto" height="auto" alt="Pasted image 20251020151141" src="https://github.com/user-attachments/assets/39b4a0fe-6b74-424c-894a-b583b632c0d7" />
Identifiants :

login : admin

password : pfsense
​

Ils ont été modifiés directement après pour sécuriser l’accès.
​

Dans Interfaces, on change les noms :

LAN → MGM

OPT1 → VMNet
​

<img width="auto" height="auto" alt="Pasted image 20251023102816" src="https://github.com/user-attachments/assets/2eebf8a6-2b73-4dea-9c9e-c583b8df595b" />
Ensuite : Interfaces > Assignments > VLANs :
​

<img width="auto" height="auto" alt="Pasted image 20251023114919" src="https://github.com/user-attachments/assets/49fcd772-fd2c-4fb8-8846-4291509055fb" />
On choisit l’interface parente : opt1.
On met le VLAN tag correspondant à notre groupe, ici : 240.
​

Puis on retourne dans Interface Assignments et on ajoute le VLAN, ce qui donne ceci :
​

<img width="auto" height="auto" alt="Pasted image 20251023115125" src="https://github.com/user-attachments/assets/fd3e28e9-61e9-431d-9a8f-2b32e0a48739" />
Maintenant, on va dans OPT2 qui est apparue :

on clique sur Enable
​

<img width="auto" height="auto" alt="Pasted image 20251023115248" src="https://github.com/user-attachments/assets/79dd35ea-0852-4023-b614-c7d9307b8a1c" /> <img width="auto" height="auto" alt="Pasted image 20251023115255" src="https://github.com/user-attachments/assets/1371fb0e-ff81-4b8f-b001-a5d830512cd2" />
on ajoute une IPv4 dans le subnet 10.24.0.0/24 (par exemple 10.24.0.254/24)
​

<img width="auto" height="auto" alt="Pasted image 20251023115610" src="https://github.com/user-attachments/assets/ee312b3e-846e-4faf-8b9e-c18d0e429f53" /> </details>


### Modifier les règles du firewall

---

<details> <summary>Cliquez pour afficher/masquer le contenu</summary>
Firewall > Rules > OPT2 puis cliquer sur Add :
​

Action : Pass

Interface : OPT2

Protocol : Any

Source : Any

Destination : Any

Description : Allow all traffic from VMNet

<img width="auto" height="auto" alt="Pasted image 20251111170724" src="https://github.com/user-attachments/assets/b04569ff-baa0-4ca8-ae69-c325de32edef" /> <img width="auto" height="auto" alt="Pasted image 20251023134114" src="https://github.com/user-attachments/assets/d36cb2cc-c433-4f5b-a947-25029cf3063c" /> </details>


### Configuration de DHCP

---

<details> <summary>Cliquez pour afficher/masquer le contenu</summary>
Services > DHCP Server > OPT2 :
​

activer Enable DHCP server on OPT2 interface

mettre le subnet 10.24.0.0/24

ajouter un pool d'adresses : 10.24.0.50 – 10.24.0.100

sauvegarder et appliquer
​

<img width="auto" height="auto" alt="Pasted image 20251111171212" src="https://github.com/user-attachments/assets/824b7c8b-164f-4ca3-88c4-3a2199718cd8" /> </details>


### Réseaux dans Proxmox

---

<details> <summary>Cliquez pour afficher/masquer le contenu</summary>
Maintenant nous allons sur la machine hyps2401 pour configurer l'hyperviseur.
Nous installons Proxmox, et la partie la plus importante concerne les adresses IP :
​

IP de l'hyperviseur : 172.31.80.24

IP gateway : 172.31.80.254

IP DNS : 172.31.80.254

FQDN : hyps2401.ephec-ti.be

Et voilà :
​

<img width="auto" height="auto" alt="Pasted image 20251023143159" src="https://github.com/user-attachments/assets/8171d966-c219-4845-a7d8-73108cdd8b25" />
Ici, on voit qu'il faut se connecter à la page :
https://172.31.80.24:8006/
​

On retourne sur le RDP :
​

username : root

mot de passe : notre mot de passe

Puis on va dans la machine :
​

<img width="auto" height="auto" alt="Pasted image 20251023145309" src="https://github.com/user-attachments/assets/1dff08cc-a166-42a0-9ccf-569c576785d0" />
On va dans Network, puis on sélectionne Create et on choisit Linux Bridge :
​

<img width="auto" height="auto" alt="Pasted image 20251023145427" src="https://github.com/user-attachments/assets/ea834581-7754-42d2-8dae-71c1d2cc9cd3" /> <img width="auto" height="auto" alt="Pasted image 20251023152301" src="https://github.com/user-attachments/assets/174de899-818d-4ad9-9887-33ffa439d6b1" />
Ici, nous avons configuré le bridge vmnets et nous avons cherché quelle interface de l'hyperviseur est connectée à stuVmNet, c’est ens19.
​

On n'oublie pas d'appliquer les changements juste après.
​

Ensuite, on va dans Disks -> ZFS :
​

<img width="auto" height="auto" alt="Pasted image 20251023153925" src="https://github.com/user-attachments/assets/314b1e47-144a-4820-9a0f-bd14eeacfe7b" /> <img width="auto" height="auto" alt="Pasted image 20251023154157" src="https://github.com/user-attachments/assets/55a0c500-8b21-411c-8d5c-854830757917" />
On sélectionne mirror (ce qui correspond à un RAID1), on donne le nom ZFS, puis Create.
​

Maintenant :
​

<img width="auto" height="auto" alt="Pasted image 20251023154335" src="https://github.com/user-attachments/assets/83a63ac4-12b7-4d90-b008-c5a9976dd883" />
On voit les 2 disques qui ont été créés. On sélectionne le stockage local,
puis on va dans ISO et on clique sur Download from URL.
​

On met cette URL :
**https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso**
​

Ensuite, il faut créer un VLAN :
On retourne sur notre hyperviseur (dans le RDP), on va dans Network, puis Create > Linux VLAN.
​

<img width="auto" height="auto" alt="Pasted image 20251023160856" src="https://github.com/user-attachments/assets/496d2938-3422-47dd-8c76-2756522f4b31" />
Ensuite, on obtient ceci :
​

<img width="auto" height="auto" alt="Pasted image 20251023161125" src="https://github.com/user-attachments/assets/661961d1-a59f-490b-bee6-89b033dd6033" />
On met :

vmnets.GID0

10.GID.0.253/24

puis Create ensuite Apply
​

Maintenant, nous avons un nouveau VLAN.
​

On peut vérifier sur notre interface Proxmox VE :
​

<img width="auto" height="auto" alt="Pasted image 20251023161338" src="https://github.com/user-attachments/assets/021f666e-e58d-40e4-a34f-df4dad39fbaa" /> </details>


### Création d'une VM

---


<details><summary>Cliquez pour afficher/masquer le contenu</summary> <img width="auto" height="auto" alt="Pasted image 20251023162129" src="https://github.com/user-attachments/assets/6febd884-9599-41a7-8845-fffda90b5d0c" />
Maintenant, nous allons créer une VM à partir de l'image que nous avons précédemment installée.
​

On laisse tout par défaut sauf :
​

OS : l’ISO Debian téléchargée précédemment

Disk : taille à 8 Go et VirtIO Block comme BUS/Device

Network : désactiver le firewall et ajouter le même tag VLAN que celui déclaré précédemment dans notre firewall, ici 240, avec le bridge vmnet

Nous avons maintenant une machine Debian qui est lancée.
​</details>


### Membres du groupe

---

DIALLO Alhssanesanée (Mumu)

ARENS Benjamin (Toruke)

MAYALA-LUNEKO Loyde (loyde07)

BOUZIANI Rajae (RajaeBou)