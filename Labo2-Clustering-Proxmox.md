# Introduction

## Cluster
A cluster is a group of multiple hypervisors connected to each other to function as a single
entity. This allows

 • Load balancing: VMs can be distributed across multiple hypervisors to optimize
resource utilization.
 • High availability: If a hypervisor fails, VMs can be automatically migrated to another
hypervisor in the cluster.
 • Scalability: It's easy to add or remove hypervisors from the cluster as needed.
 • Centralized management: A hypervisor cluster is typically managed by centralized

management software1, which allows for oversight and control of all hypervisors and
VMs.

## ZFS and LVM
To manage the storage space offered by the disks, proxmox offers several technologies, two of
which will be discussed in this laboratory

### ZFS
ZFS is a file system combined with a logical volume manager. It allows you to configure a
storage space that can be used by proxmox to store virtual disks while offering the possibility of
distributing this storage space over several disks using RAID technologies.
ZFS also offers other more advanced features

 • Error correction
 • Snapshot
 • Deduplication
 • Data compression

### LVM
LVM (Logical Volume Manager) is a Linux partition management tool that offers more flexibility
than traditional tools.

It allows you to configure a storage space that can be used by proxmox to store virtual disks.
It is known to be easier to use and lighter than ZFS, but it offers fewer advanced features since
it only natively offers snapshot management.

## Schéma Infrastructure Réseau

![Shema_1-TP_2 drawio](https://github.com/user-attachments/assets/f4364816-a3ff-4322-99aa-52210cc294f1)

## Préinstallation

Il faut installer un autre hyperviseur : **hyps2402** (adresse IP .1gid).

Puis modifier les dépôts Proxmox qui sont, par défaut, en version *Enterprise* et les remplacer par les dépôts *No-Subscription*.  
Pour cela, il faut aller dans la console des deux hyperviseurs.

### En ligne de commande :

- Aller dans `/etc/apt/sources.list.d/`
- Renommer `pve-enterprise.sources` en `pve-enterprise.sources.bak` (pour ne plus l’utiliser)
- Créer un fichier `proxmox.sources` avec les lignes suivantes :

  
````
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg  
````


### Sur Proxmox directement :

https://www.linuxtricks.fr/wiki/proxmox-activer-les-mises-a-jour-sans-abonnement-no-subscription

<img width="auto" height="auto" alt="Pasted image 20251110105753" src="https://github.com/user-attachments/assets/e32d3cf5-0bc6-4005-9bef-16e09e3e573d" />

- Aller dans **Updates**
- Cliquer sur **Add**
- Ajouter le dépôt *No-Subscription*
- Désactiver les dépôts *Enterprise*
- **Reload**

---

## Instructions :

---

### Chaque interface des hyperviseurs :

**hyps2401 :**

<img width="auto" height="auto" alt="Pasted image 20251110145926" src="https://github.com/user-attachments/assets/65219287-c882-4ac8-a322-90f9cde21881" />

| Interface (CLI) | Adresse MAC        | Pont Linux (Proxmox) | Usage / Rôle                 |
|-----------------|--------------------|----------------------|------------------------------|
| ens18           | bc:24:11:f4:58:65  | vmbr0                | Management (MGM)             |
| ens19           | bc:24:11:c5:3d:6e  | vmnets               | Réseau des VMs (Service)     |
| ens20           | bc:24:11:1c:b2:fa  | migration             | Réseau de migration          |
| ens21           | bc:24:11:a8:2d:72  | san                   | Réseau de stockage (iSCSI)   |

**hyps2402 :**

<img width="auto" height="auto" alt="Screenshot From 2025-11-10 14-59-07" src="https://github.com/user-attachments/assets/e76c51e3-ae20-4e6c-a833-448e3b1f7b70" />

| Interface (CLI) | Adresse MAC        | Pont Linux (Proxmox) | Usage / Rôle                 |
|-----------------|--------------------|----------------------|------------------------------|
| ens18           | bc:24:11:56:ca:9e  | vmbr0                | Management (MGM)             |
| ens19           | bc:24:11:11:1a:c1  | vmnets               | Réseau des VMs (Service)     |
| ens20           | bc:24:11:8e:b6:43  | migration             | Réseau de migration          |
| ens21           | bc:24:11:0f:29:6c  | san                   | Réseau de stockage (iSCSI)   |

---

### Configuration des réseaux :

Dans les instructions, il faut créer **3 nouveaux bridges** pour les 2 hyperviseurs.

**1. Bridge SAN**
- Donner l’IP `10.250.0.24` pour *hyps2401* et `10.250.0.124` pour *hyps2402*
- Le lier à l’interface physique : d’après le tableau ci-dessus, pour *san* le lien est *stuSan*, donc `ens21`
- Régler le MTU à `9000`

**2. Bridge migration**
- Donner les IP `10.250.1.24` et `10.250.1.124`
- Lier avec *stuMig* (voir le tableau)

**3. Bridge vmNet**
- Ne pas lui attribuer d’IP
- Activer les VLANs
- Lier avec *stuVmNet*

Voici la configuration finale :

<img width="auto" height="auto" alt="Pasted image 20251110155550" src="https://github.com/user-attachments/assets/319be332-fe63-4c8b-b2a7-956801c69bc5" />

---

### Création d’un cluster :

- Sur le premier hyperviseur (*hyps2401*), là où se trouvent les VMs :
  - `Datacenter > Cluster > Create Cluster`
  - Modifier le nom en `cluster-24`
  - Choisir le bridge **migration** pour le réseau du cluster (`10.250.1.24`)

**Récupérer les informations pour joindre le cluster :**
- Depuis *hyps2401* :
  - `Datacenter > Cluster > Join Information`
- Aller sur *hyps2402* :
  - `Datacenter > Cluster > Join Cluster`

(Il faut entrer le mot de passe d’accès à l’hyperviseur et choisir le réseau **migration**)

Ensuite aller dans :

`Datacenter > Machines > Options > Migration Settings`

Et sélectionner, au niveau du cluster, le réseau de migration précédemment créé.

<img width="auto" height="auto" alt="Screenshot From 2025-11-19 10-26-29" src="https://github.com/user-attachments/assets/fb239452-180c-401d-a223-8f8f39e3e4f1" />

---

### Configuration du SAN :

`Datacenter > Storage > Add > iSCSI`

Puis créer un nouveau stockage iSCSI :

- *ID* : `san-iSCSI`
- *Portal* : `10.250.0.205`  
  (Basé sur l’instruction `10.250.0.2HYPID` et le fait que notre hyperviseur parent est `hyp-05`)
- *Target* : choisir la target de son groupe  
  (j’ai choisi *hyps2401* car c’est notre hyperviseur principal)
- *Node* : sélectionner tous les hyperviseurs du groupe

**Création d’un LVM :**

`Datacenter > Storage > Add > LVM`

- *ID* : `LVM`
- *Base storage* : `san-iSCSI (iSCSI)`
- *Base volume* : `CH 00 ID 0 LUN`
- *Volume group* : `24`
- *Shared* : activé

---

### Validation

Pour migrer une VM, il suffit d’appuyer sur le bouton **Migrate** et de choisir le disque sur lequel on souhaite migrer la VM.

---

### Troubleshooting

Si, comme moi, vous avez utilisé un CD/DVD pour créer la VM, vous devrez aller dans le matériel pour le supprimer.

`VM > Hardware > CD/DVD Drive`

Puis éditer et sélectionner **Do not use any media** :

<img width="auto" height="auto" alt="Screenshot From 2025-11-20 03-20-40" src="https://github.com/user-attachments/assets/021874db-71c7-48cb-8b4a-8e3774ef8263" />

Ensuite, vous pourrez migrer la VM facilement.

---

## Membres du groupe :

- DIALLO Alhssanesanée (Mumu)
- ARENS Benjamin (Toruke)
- MAYALA-LUNEKO Loyde (loyde07)
- BOUZIANI Rajae (RajaeBou)
