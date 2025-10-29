# LABO-1

on commance par se connecter au site sur le réseau de l'école via cette adresse : https://hyp-01.lab.ephec-ti.be
on a déjà modifier le mot de passe qui était Test1234! pour un autre en groupe
![[Screenshot From 2025-09-29 15-46-34.png]]

dans le cours ont nous demande de lancer la machine fwns2401:

![[Screenshot From 2025-09-29 15-46-48.png]]

pour l'adresse mac elle se trouve dans Hardware et c'est : ![[Pasted image 20251012130320.png]]
maintenant il faut aller configurer un firewall ont va donc installer pfsence sur la machine fwns2401 ont va dans la console et ont vois ceci ![[Pasted image 20251012130839.png]]
ici ont va utilise la Wan (stuWan) 
après il faut configurer l'adresse ip pour cela il faut aller dans DHCP (client)
![[Pasted image 20251012131422.png]]
puis aller dans ip mettre l'adresse 172.31.90.24/24 et 172.31.90.254 pour dns et gateway
![[Pasted image 20251012140156.png]]
il n'est pas necessaire de configurer la Lan ici donc ont va pouvoir configurer le pfsence sur un ordinateur maintenant
après il faut accepter tout pour qu'il install pfsense ensuite on se retrouve dans un terminal et la il faut configurer les noms si dessous :
![[Pasted image 20251012152158.png]]
en suite nous devont mettre une adresse ip au interface :
![[Pasted image 20251012162229.png]]
dans le labo ont nous demande de mettre les diffrentes adresse ip pour le  wan le lan 
![[Pasted image 20251012162422.png]]
ATTENTION !!! ne pas activer le dhcp ![[Pasted image 20251012162506.png]]
Give ip 172.31.80.2GID/24 to your LAN interface

pour se connecter j'ai du installer remmina pour me connecter au mgm

puis aller sur l'adresse donnée qui est : ![[Pasted image 20251020151613.png]]
comme nous sommes le groupe 24 c'est bien 193.190.65.82:33895

![[Pasted image 20251020151948.png]]
puis entrer le username : stu24 mdp : *notre mdp*

puis il faut se connecter a la machine linux (xubuntu)

![[Pasted image 20251020151141.png]]

login : admin
password : **notre mot de passe**

dans interface on a changer les noms de la LAN en MGM et OPT1 en VMNet

![[Pasted image 20251023102816.png]]
Interfaces > Assignments > VLANs

ici 
![[Pasted image 20251023114919.png]]
on choisi l'interface parent pour : *opt1*
et le VLAN tag par rapport a notre groupe ici : 24

puis on retourne dans *interface Assignments*

et on ajoute la vlan se qui nous donne ceci : 
![[Pasted image 20251023115125.png]]

maintenant on va dans OPT2 qui et apparus
- on click sur enable
![[Pasted image 20251023115248.png]]![[Pasted image 20251023115255.png]]

- on ajoute une ipv4 ici:
 ![[Pasted image 20251023115454.png]]
 10.GID.0.0/24 subnet
![[Pasted image 20251023115610.png]]

![[Pasted image 20251023132603.png]]

aller dans Firewall/rules/OPT2 puis ajouter ![[Pasted image 20251023134114.png]]
metter comme action pass puis comme protocol changer tcp par any

maintenant il faut activer le server dhcp pour cela allons dans 

Services/DHCP Server/OPT2

![[Pasted image 20251023134542.png]]
- cocher la case enable DHCP server on OPT2 interface 
- dans primary address pool dans address pool range ajouter l'address 10.24.0.50 a 10.24.0.100

![[Pasted image 20251023135120.png]]

maintenant nous avons fini avec le RDP nous pouvons retourner dans notre proxmox

maintenant nous allons sur la machine hyps2401 pour configurer l'hyperviseur nous installon proxmox la partie la plus important c'est les adresses ips : 

- ip de l'hyperviseur c'est : 172.31.80.24
- ip gateway : 172.31.80.254
- ip dns : 172.31.80.254
- le fqdn c'est : hyps2401.ephec-ti.be

et voila :

![[Pasted image 20251023143159.png]]
ici on vois qu'il faut se connecter a la page https://172.31.80.24:8006 

pour cela il faut encore utiliser un RDP : 

![[Pasted image 20251023144223.png]]

le username : root 
le mdp : $benben$

puis aller dans la machine :
![[Pasted image 20251023145309.png]]
on va dans network et puis tu selectionne Create et selectionner linux Brindge
![[Pasted image 20251023145427.png]]
![[Pasted image 20251023152301.png]]
alors ici nous avons configurer le **vmnets** et nous avons cherche quel interface de l'hyperviseur qui est connecter a stuVmNet qui est **ens19** 

on n'oublie pas d'appliquer les changements juste après

on va après dans le disks -> ZFS :
![[Pasted image 20251023153925.png]]
![[Pasted image 20251023154157.png]]

selectionner le mirror RAID1
nom ZFS puis create

maintenant :
![[Pasted image 20251023154335.png]]
on vois c'est 2 disque qui ont été crée on selectionne le local
:
puis on va dans iso puis on va dans Downloads from url

on met cette url :
**https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso

puis il faut crée un vlan :
allons dans notre hyperviseur (dans le RDP) puis allons dans network et appuions sur create
puis linux vlan
![[Pasted image 20251023160856.png]]

ensuite ont a ceci :
![[Pasted image 20251023161125.png]]
on met :
- vmnets.GUI0
- 10.GUI.0.253/24
- puis create ensuite apply

maintenant nous avons un nouveau vlan :

on peux vérifier sur notre proxmox ve:

![[Pasted image 20251023161338.png]]


## crée une vm
![[Pasted image 20251023162129.png]]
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
