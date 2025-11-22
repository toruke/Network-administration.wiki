# LABO-1

On commence par se connecter au site sur le réseau de l'école via cette adresse : https://hyp-01.lab.ephec-ti.be
On a déjà modifier le mot de passe qui était Test1234! pour un autre en groupe

<img width="auto" height="auto" alt="Screenshot From 2025-09-29 15-46-34" src="https://github.com/user-attachments/assets/129d73d7-74b2-460c-8c75-c4b7f6f22640" />

dans le cours ont nous demande de lancer la machine fwns2401:

<img width="auto" height="auto" alt="Screenshot From 2025-09-29 15-46-48" src="https://github.com/user-attachments/assets/457630a5-36c8-48de-95fc-871c13514b6d" />

pour l'adresse mac elle se trouve dans Hardware et c'est : 
<img width="auto" height="auto" alt="Pasted image 20251012130320" src="https://github.com/user-attachments/assets/d440193a-de1e-4545-896f-71cccdb81cf1" />
maintenant il faut aller configurer un firewall ont va donc installer pfsence sur la machine fwns2401 ont va dans la console et ont vois ceci 
<img width="auto" height="auto" alt="Pasted image 20251012130839" src="https://github.com/user-attachments/assets/7b090de4-efbc-4fec-8deb-1f3cec3035a7" />

ici ont va utilise la Wan (stuWan) 
après il faut configurer l'adresse ip pour cela il faut aller dans DHCP (client)
<img width="auto" height="auto" alt="Pasted image 20251012131422" src="https://github.com/user-attachments/assets/162a7232-0ed9-4110-a1d4-6ecbdccb39ce" />

puis aller dans ip mettre l'adresse 172.31.90.24/24 et 172.31.90.254 pour dns et gateway
<img width="auto" height="auto" alt="Pasted image 20251012140156" src="https://github.com/user-attachments/assets/304350d9-54b1-4993-83cb-63d989bd937d" />

il n'est pas necessaire de configurer la Lan ici donc ont va pouvoir configurer le pfsence sur un ordinateur maintenant
après il faut accepter tout pour qu'il install pfsense ensuite on se retrouve dans un terminal et la il faut configurer les noms si dessous :
<img width="auto" height="auto" alt="Pasted image 20251012152158" src="https://github.com/user-attachments/assets/1b7588aa-a652-48a2-9eab-4555d230cee4" />

en suite nous devont mettre une adresse ip au interface :
<img width="auto" height="auto" alt="Pasted image 20251012162229" src="https://github.com/user-attachments/assets/362fec6a-1e85-4c49-9d0b-58f2cbe8e96d" />

dans le labo ont nous demande de mettre les diffrentes adresse ip pour le  wan le lan 
<img width="auto" height="auto" alt="Pasted image 20251012162422" src="https://github.com/user-attachments/assets/cce8ca82-7b99-4842-a063-eaafaefa04e0" />

ATTENTION !!! ne pas activer le dhcp 
<img width="auto" height="auto" alt="Pasted image 20251012162506" src="https://github.com/user-attachments/assets/0b88c1b3-2e1d-4c63-8f87-0cfec5f8975b" />

Give ip 172.31.80.2GID/24 to your LAN interface

pour se connecter j'ai du installer remmina pour me connecter au mgm

puis aller sur l'adresse donnée qui est : []
comme nous sommes le groupe 24 c'est bien 193.190.65.82:33895

[]
puis entrer le username : stu24 mdp : *notre mdp*

puis il faut se connecter a la machine linux (xubuntu)

[]

login : admin
password : **notre mot de passe**

dans interface on a changer les noms de la LAN en MGM et OPT1 en VMNet

[]
Interfaces > Assignments > VLANs

ici 
[]
on choisi l'interface parent pour : *opt1*
et le VLAN tag par rapport a notre groupe ici : 24

puis on retourne dans *interface Assignments*

et on ajoute la vlan se qui nous donne ceci : 
[]

maintenant on va dans OPT2 qui et apparus
- on click sur enable
[]
[]
- on ajoute une ipv4 ici:
[]
 10.GID.0.0/24 subnet
[]

[]

aller dans Firewall/rules/OPT2 puis ajouter []
metter comme action pass puis comme protocol changer tcp par any

maintenant il faut activer le server dhcp pour cela allons dans 

Services/DHCP Server/OPT2

[]
- cocher la case enable DHCP server on OPT2 interface 
- dans primary address pool dans address pool range ajouter l'address 10.24.0.50 a 10.24.0.100

[]

maintenant nous avons fini avec le RDP nous pouvons retourner dans notre proxmox

maintenant nous allons sur la machine hyps2401 pour configurer l'hyperviseur nous installon proxmox la partie la plus important c'est les adresses ips : 

- ip de l'hyperviseur c'est : 172.31.80.24
- ip gateway : 172.31.80.254
- ip dns : 172.31.80.254
- le fqdn c'est : hyps2401.ephec-ti.be

et voila :

[]
ici on vois qu'il faut se connecter a la page https://172.31.80.24:8006 

pour cela il faut encore utiliser un RDP : 

[]

le username : root 
le mdp : $benben$

puis aller dans la machine :
[]
on va dans network et puis tu selectionne Create et selectionner linux Brindge
[]
[]
alors ici nous avons configurer le **vmnets** et nous avons cherche quel interface de l'hyperviseur qui est connecter a stuVmNet qui est **ens19** 

on n'oublie pas d'appliquer les changements juste après

on va après dans le disks -> ZFS :
[]
[]

selectionner le mirror RAID1
nom ZFS puis create

maintenant :
[]
on vois c'est 2 disque qui ont été crée on selectionne le local
:
puis on va dans iso puis on va dans Downloads from url

on met cette url :
**https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso

puis il faut crée un vlan :
allons dans notre hyperviseur (dans le RDP) puis allons dans network et appuions sur create
puis linux vlan
[]

ensuite ont a ceci :
[]
on met :
- vmnets.GUI0
- 10.GUI.0.253/24
- puis create ensuite apply

maintenant nous avons un nouveau vlan :

on peux vérifier sur notre proxmox ve:

[]


## crée une vm
[]
maintenant nous allons crée une vm via a l'image que nous avons précédament installer 

il faut mettre tout par défaut sauf 
- os : qu'on a précédament télécharger
- Disk : mettre la taille a 8go et choisir VirtIO Bloc comme BUS/Device
- network : desactiver le firewall et ajouter le meme tag vlan qu'on a déclarer précédament dans notre firewall

nous avons maintenant une machine debian qui est lancer .

## Membres du groupe :

   - DIALLO Alhssanesanée (Mumu) 
   - ARENS Benjamin (Toruke)
   - MAYALA-LUNEKO Loyde (Loyde07)
   - BOUZIANI Rajae (RajaeBou)
