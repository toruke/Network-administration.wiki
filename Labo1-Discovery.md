# LABO-1

## Shéma de l'infrastructure Réseau

<img width="1091" height="759" alt="image" src="https://github.com/user-attachments/assets/3e85e9b4-5111-44b0-be59-ff8bb699504e" />




## introduction
<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>
On commence par se connecter au site sur le réseau de l'école via cette adresse : https://hyp-01.lab.ephec-ti.be

On a déjà modifier le mot de passe qui était Test1234! pour un autre en groupe

<img width="auto" height="auto" alt="Screenshot From 2025-09-29 15-46-34" src="https://github.com/user-attachments/assets/129d73d7-74b2-460c-8c75-c4b7f6f22640" />

dans le cours ont nous demande de lancer la machine fwns2401:

<img width="auto" height="auto" alt="Screenshot From 2025-09-29 15-46-48" src="https://github.com/user-attachments/assets/457630a5-36c8-48de-95fc-871c13514b6d" />

pour l'adresse mac elle se trouve dans Hardware et c'est : 

<img width="auto" height="auto" alt="Pasted image 20251012130320" src="https://github.com/user-attachments/assets/d440193a-de1e-4545-896f-71cccdb81cf1" />

</details>

---

## installation pfsense :

<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>

maintenant il faut aller configurer un firewall ont va donc installer pfsence sur la machine fwns2401 ont va dans la console et ont vois ceci :

<img width="auto" height="auto" alt="Pasted image 20251012130839" src="https://github.com/user-attachments/assets/7b090de4-efbc-4fec-8deb-1f3cec3035a7" />

ici ont va utilise la Wan (stuWan) 
après il faut configurer l'adresse ip pour cela il faut aller dans DHCP (client)

<img width="auto" height="auto" alt="Pasted image 20251012131422" src="https://github.com/user-attachments/assets/162a7232-0ed9-4110-a1d4-6ecbdccb39ce" />

puis aller dans ip mettre l'adresse 172.31.90.24/24 et 172.31.90.254 pour dns et gateway

<img width="auto" height="auto" alt="Pasted image 20251012140156" src="https://github.com/user-attachments/assets/304350d9-54b1-4993-83cb-63d989bd937d" />

Il n'est pas necessaire de configurer la Lan ici donc ont va pouvoir configurer le pfsence sur un ordinateur maintenant
après il faut accepter tout pour qu'il install pfsense ensuite on se retrouve dans un terminal et la il faut configurer les noms si dessous :

<img width="auto" height="auto" alt="Pasted image 20251012152158" src="https://github.com/user-attachments/assets/1b7588aa-a652-48a2-9eab-4555d230cee4" />

En suite nous devont mettre une adresse ip au interface :
<img width="auto" height="auto" alt="Pasted image 20251012162229" src="https://github.com/user-attachments/assets/362fec6a-1e85-4c49-9d0b-58f2cbe8e96d" />

Dans le labo ont nous demande de mettre les diffrentes adresse ip pour le  wan le lan 
<img width="auto" height="auto" alt="Pasted image 20251012162422" src="https://github.com/user-attachments/assets/cce8ca82-7b99-4842-a063-eaafaefa04e0" />

ATTENTION !!! ne pas activer le dhcp 

<img width="auto" height="auto" alt="Pasted image 20251012162506" src="https://github.com/user-attachments/assets/0b88c1b3-2e1d-4c63-8f87-0cfec5f8975b" />

Give ip 172.31.80.2GID/24 to your LAN interface
</details>

---

## configuration des vlan : 

<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>

puis aller sur l'adresse donnée qui est :
- ``193.190.65.82:33895``

pour modifier les vlans et la configuration de pfsense nous devons aller sur le Mgm ensuite aller sur un navigateur et taper l'adresse de pfsense ici 172.31.80.224 :

<img width="auto" height="auto" alt="Pasted image 20251020151141" src="https://github.com/user-attachments/assets/39b4a0fe-6b74-424c-894a-b583b632c0d7" />

login : admin
password : pfsense

*il a été modifier directement pour rendre le tout sécuriser*

dans interface on a changer les noms de la LAN en MGM et OPT1 en VMNet

<img width="auto" height="auto" alt="Pasted image 20251023102816" src="https://github.com/user-attachments/assets/2eebf8a6-2b73-4dea-9c9e-c583b8df595b" />

Interfaces > Assignments > VLANs

ici 

<img width="auto" height="auto" alt="Pasted image 20251023114919" src="https://github.com/user-attachments/assets/49fcd772-fd2c-4fb8-8846-4291509055fb" />

on choisi l'interface parent pour : *opt1*
et le VLAN tag par rapport a notre groupe ici : 240

puis on retourne dans *interface Assignments*

et on ajoute la vlan se qui nous donne ceci : 

<img width="auto" height="auto" alt="Pasted image 20251023115125" src="https://github.com/user-attachments/assets/fd3e28e9-61e9-431d-9a8f-2b32e0a48739" />

maintenant on va dans OPT2 qui et apparus
- on click sur enable

<img width="auto" height="auto" alt="Pasted image 20251023115248" src="https://github.com/user-attachments/assets/79dd35ea-0852-4023-b614-c7d9307b8a1c" />

<img width="auto" height="auto" alt="Pasted image 20251023115255" src="https://github.com/user-attachments/assets/1371fb0e-ff81-4b8f-b001-a5d830512cd2" />

- on ajoute une ipv4 et cette adresses 10.24.0.0/24 subnet :

<img width="auto" height="auto" alt="Pasted image 20251023115610" src="https://github.com/user-attachments/assets/ee312b3e-846e-4faf-8b9e-c18d0e429f53" />

</details>

---

## modifier les règles de firewall : 

<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>
Firewall > Rules > OPT2 cliquer sur Add :
  - Action: `Pass` 
  - Interface: `OPT2` 
  - Protocol: `Any` 
  - Source: `Any` 
  - Destination: `Any` 
  - Description: `Allow all traffic from VMNet`

<img width="auto" height="auto" alt="Pasted image 20251111170724" src="https://github.com/user-attachments/assets/b04569ff-baa0-4ca8-ae69-c325de32edef" />

<img width="auto" height="auto" alt="Pasted image 20251023134114" src="https://github.com/user-attachments/assets/d36cb2cc-c433-4f5b-a947-25029cf3063c" />

</details>

---

## configuration de dhcp :

<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>
Services > DHCP Server > OPT2

- activer `enable dhcp server on OPT2 interface` 
- mettre le subnet 10.24.0.0/24
- ajouter une pool d'adresses 10.24.0.50 - 10.24.0.100
- sauvegarder et appliquer.

<img width="auto" height="auto" alt="Pasted image 20251111171212" src="https://github.com/user-attachments/assets/824b7c8b-164f-4ca3-88c4-3a2199718cd8" />

</details>

---

## réseaux dans proxmox

<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>
maintenant nous allons sur la machine hyps2401 pour configurer l'hyperviseur nous installon proxmox la partie la plus important c'est les adresses ips : 

- ip de l'hyperviseur c'est : 172.31.80.24
- ip gateway : 172.31.80.254
- ip dns : 172.31.80.254
- le fqdn c'est : hyps2401.ephec-ti.be

et voila :

<img width="auto" height="auto" alt="Pasted image 20251023143159" src="https://github.com/user-attachments/assets/8171d966-c219-4845-a7d8-73108cdd8b25" />

ici on vois qu'il faut se connecter a la page https://172.31.80.24:8006 

retourner sur le rdp :

le username : root 
le mdp : **notre mot de passe**

puis aller dans la machine :

<img width="auto" height="auto" alt="Pasted image 20251023145309" src="https://github.com/user-attachments/assets/1dff08cc-a166-42a0-9ccf-569c576785d0" />

on va dans network et puis tu selectionne Create et selectionner linux Bridge

<img width="auto" height="auto" alt="Pasted image 20251023145427" src="https://github.com/user-attachments/assets/ea834581-7754-42d2-8dae-71c1d2cc9cd3" />
<img width="auto" height="auto" alt="Pasted image 20251023152301" src="https://github.com/user-attachments/assets/174de899-818d-4ad9-9887-33ffa439d6b1" />
alors ici nous avons configurer le **vmnets** et nous avons cherche quel interface de l'hyperviseur qui est connecter a stuVmNet qui est **ens19** 

on n'oublie pas d'appliquer les changements juste après

on va après dans le disks -> ZFS :
<img width="auto" height="auto" alt="Pasted image 20251023153925" src="https://github.com/user-attachments/assets/314b1e47-144a-4820-9a0f-bd14eeacfe7b" />
<img width="auto" height="auto" alt="Pasted image 20251023154157" src="https://github.com/user-attachments/assets/55a0c500-8b21-411c-8d5c-854830757917" />

selectionner mirror (se qui est enfait le RAID1)
nom ZFS puis create

maintenant :

<img width="auto" height="auto" alt="Pasted image 20251023154335" src="https://github.com/user-attachments/assets/83a63ac4-12b7-4d90-b008-c5a9976dd883" />

on vois c'est 2 disque qui ont été crée on selectionne le local:
puis on va dans iso puis on va dans Downloads from url

on met cette url :
**https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso

puis il faut crée un vlan :
allons dans notre hyperviseur (dans le RDP) puis allons dans network et appuions sur create
puis linux vlan

<img width="auto" height="auto" alt="Pasted image 20251023160856" src="https://github.com/user-attachments/assets/496d2938-3422-47dd-8c76-2756522f4b31" />

ensuite ont a ceci :

<img width="auto" height="auto" alt="Pasted image 20251023161125" src="https://github.com/user-attachments/assets/661961d1-a59f-490b-bee6-89b033dd6033" />

on met :
- vmnets.GUI0
- 10.GUI.0.253/24
- puis create ensuite apply

maintenant nous avons un nouveau vlan :

on peux vérifier sur notre proxmox ve:

<img width="auto" height="auto" alt="Pasted image 20251023161338" src="https://github.com/user-attachments/assets/021f666e-e58d-40e4-a34f-df4dad39fbaa" />

</details>

---

## crée une vm

<details>
<summary>Cliquez pour afficher/masquer le contenu</summary>
<img width="auto" height="auto" alt="Pasted image 20251023162129" src="https://github.com/user-attachments/assets/6febd884-9599-41a7-8845-fffda90b5d0c" />

maintenant nous allons crée une vm via a l'image que nous avons précédament installer 

il faut mettre tout par défaut sauf 
- os : qu'on a précédament télécharger
- Disk : mettre la taille a 8go et choisir VirtIO Bloc comme BUS/Device
- network : desactiver le firewall et ajouter le meme tag vlan qu'on a déclarer précédament dans notre firewall ici 240 le bridge est vmnet
  
  fwns2401

nous avons maintenant une machine debian qui est lancer .

</details>

---

## Membres du groupe :

   - DIALLO Alhssanesanée (Mumu) 
   - ARENS Benjamin (Toruke)
   - MAYALA-LUNEKO Loyde (Loyde07)
   - BOUZIANI Rajae (RajaeBou)
