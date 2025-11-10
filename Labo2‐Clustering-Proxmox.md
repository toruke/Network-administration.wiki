
## Préinstallation

il faut installer un autre hyperviseur le hyps2402 (adress ip .1gid )

puis modifier les repos proxmox qui sont de base en entreprise et les modifiers en *No-Subscription* pour cela il faut aller dans la console des deux hyperviseur 

### En ligne de command  :

- chercher dans /etc/apt/source.list.d/ 
- rename pve-enterprise.sources en pve-enterprise.sources.bk (pour ne plus l'utiliser)
- crée un fichier proxmox.sources avec ces lignes :
  
````
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg  
````

### sur proxmox directement : 

https://www.linuxtricks.fr/wiki/proxmox-activer-les-mises-a-jour-sans-abonnement-no-subscription

<img width="auto" height="auto" alt="Pasted image 20251110105753" src="https://github.com/user-attachments/assets/e32d3cf5-0bc6-4005-9bef-16e09e3e573d" />

- aller dans updates 
- cliquer sur add 
- ajouter le repot no-subscription
- desactiver les repos entreprise
- reload

---

## Instruction : 

---

*chaque interface des hyperviseurs:*

**hyps2401 :** 
<img width="auto" height="auto" alt="Pasted image 20251110145926" src="https://github.com/user-attachments/assets/65219287-c882-4ac8-a322-90f9cde21881" />

**hyps2402 :** 

<img width="auto" height="auto" alt="Screenshot From 2025-11-10 14-59-07" src="https://github.com/user-attachments/assets/e76c51e3-ae20-4e6c-a833-448e3b1f7b70" />

---

### Configuration des networks : 

dans les instructions il faut crée 3 nouveau bridge pour les 2 hyperviseurs

**1. le bridge san**
   - donnée l'ip 10.250.0.24 pour *hyps2401* et 10.250.0.124 pour *hyps2402*
   - le lier au interface physique ici nous avons besoin du tableau ci dessus et pour *san* le lien c'est *stuSan* donc la *ens21*
   - set le mtu a 9000
**2.  migration**
- donnée l'ip 10.250.1.24 et 10.250.1.124
- stuMig (chercher dans le tableau)
**3. vmNet**
- ne pas lui donnée d'ip
- activer les vlans dessus
- lier avec stuVmNet

voici la configuration après : 

<img width="auto" height="auto" alt="Pasted image 20251110155550" src="https://github.com/user-attachments/assets/319be332-fe63-4c8b-b2a7-956801c69bc5" />

### Creation d'un cluster : 

- dans le premier hyperviseur (*hyps2401*) la ou ont a nos VMs aller dans 
  Datacenter > Cluster > Create Cluster 
  - modifier le nom pour cluster-24
  - choisir le bridge migration pour le réseaux du cluster (10.250.1.24 )

**récupérer les infos pour joins le cluster :**
depuis le hyps2401
- Datacenter > Cluster > Join Information
- aller dans hyps2402 et Datacenter > Cluster > Join Cluster 

(il faut mettre le mot de passe d'accès a l'hyperviser & choisir le network migration)

### Configuration de san :

Datacenter > Storage > Add > iSCSI
puis crée un nouveau iSCSI

- on remplis les differents champs :
  - *ID :* san-iSCSI
  - *Portal :* 10.250.0.205 car il faut prendre l'hyperviseur parents
  - *Target :* choisir la target de sont groupe
  - *node :* selectionner tout les hyperviseur du groupe

- creation d'un LVM aller dans 
  data center > Storage > Add > LVM
  - *ID :* LVM 
  - *Base storage :* san-iSCSI (iSCSI)
  - *Base volume :* CH 00 ID 0 LUN 
  - *volume group :* 24
  - *Shared :* enable

### Validation
