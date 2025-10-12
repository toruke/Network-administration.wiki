# Labo-1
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