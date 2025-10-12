# LABO-1

on commance par se connecter au site sur le réseau de l'école via cette adresse : https://hyp-01.lab.ephec-ti.be
on a déjà modifier le mot de passe qui était Test1234! pour un autre en groupe

<img width="837" height="551" alt="Screenshot From 2025-09-29 15-46-34" src="https://github.com/user-attachments/assets/9edc30ae-f7fc-485c-bd84-5fca43a510f2" />

dans le cours ont nous demande de lancer la machine fwns2401:

<img width="837" height="551" alt="Screenshot From 2025-09-29 15-46-48" src="https://github.com/user-attachments/assets/b758c604-e43b-4fcf-afca-01c23bfea140" />


pour l'adresse mac elle se trouve dans Hardware et c'est : 

<img width="468" height="26" alt="Pasted image 20251012130320" src="https://github.com/user-attachments/assets/84c1961b-1091-4195-ad19-3d32840dad3d" />

maintenant il faut aller configurer un firewall ont va donc installer pfsence sur la machine fwns2401 ont va dans la console et ont vois ceci 

<img width="635" height="355" alt="Pasted image 20251012130839" src="https://github.com/user-attachments/assets/af871b55-9a31-4852-868d-821d6baf681b" />

ici ont va utilise la Wan (stuWan) 
après il faut configurer l'adresse ip pour cela il faut aller dans DHCP (client)
<img width="634" height="352" alt="Pasted image 20251012131422" src="https://github.com/user-attachments/assets/06c7605d-51d9-4df2-b610-bdba2eca2ca2" />


puis aller dans ip mettre l'adresse 172.31.90.24/24 et 172.31.90.254 pour dns et gateway

<img width="636" height="355" alt="Pasted image 20251012140156" src="https://github.com/user-attachments/assets/ce3943ba-074c-4ae6-be9c-241bd062d55a" />

il n'est pas necessaire de configurer la Lan ici donc ont va pouvoir configurer le pfsence sur un ordinateur maintenant
après il faut accepter tout pour qu'il install pfsense ensuite on se retrouve dans un terminal et la il faut configurer les noms si dessous :

<img width="234" height="88" alt="Pasted image 20251012152158" src="https://github.com/user-attachments/assets/d24302e9-f463-4759-adf7-4e81eaf3835f" />

en suite nous devont mettre une adresse ip au interface :

<img width="1145" height="478" alt="Pasted image 20251012162229" src="https://github.com/user-attachments/assets/533d5055-a285-46cf-b90f-7fadbd9de821" />

dans le labo ont nous demande de mettre les diffrentes adresse ip pour le  wan le lan 

<img width="934" height="208" alt="Pasted image 20251012162422" src="https://github.com/user-attachments/assets/d5539468-1cb5-4109-a051-9a5f6afeb6e9" />

ATTENTION !!! ne pas activer le dhcp 

<img width="929" height="89" alt="Pasted image 20251012162506" src="https://github.com/user-attachments/assets/017df506-6271-4003-ba3c-d1e96df584aa" />

Give ip 172.31.80.2GID/24 to your LAN interface