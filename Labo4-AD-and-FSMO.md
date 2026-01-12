# Rapport Labo 4 : Active Directory & Rôles FSMO

## Shéma Infrastructure Réseau

![Shema_1-TP_4 drawio](https://github.com/user-attachments/assets/b2ada12c-19a5-45d2-8ffb-c931104f26da)

## 1. Introduction et Architecture

### Objectif

L'objectif de ce laboratoire est de comprendre et manipuler les rôles **FSMO** (Flexible Single Master Operations). Dans une architecture Active Directory, bien que la plupart des opérations soient "Multi-Maîtres" (réalisables sur n'importe quel serveur), 5 tâches critiques sont confiées à des serveurs uniques pour éviter les conflits. Nous allons simuler des pannes sur ces serveurs maîtres pour observer les impacts .

### État de l'Infrastructure

Pour réaliser ces tests, l'infrastructure a été étendue avec un second contrôleur de domaine (redondance) et un domaine enfant (simulation multi-domaines) .

* **SRV-AD-01 :** Contrôleur Racine (Détenteur initial des 5 rôles FSMO).
* **SRV-AD-02 :** Contrôleur Secondaire (Utilisé pour tester les opérations quand le 01 est éteint).
* **SRV-AD-CHILD :** Contrôleur du domaine enfant `child.ad.group24...` (Pour le test Infrastructure Master).

---

## 2. Tests de Résilience : Rôles de Forêt

Ces rôles sont uniques pour toute la forêt Active Directory.

### 2.1. Le Maître de Schéma (Schema Master)

**Rôle :** Il est le seul autorisé à modifier la structure de la base de données AD (ajout de classes ou d'attributs, ex: pour installer Exchange).

* **Scénario de panne :** Le serveur maître (`SRV-AD-01`) est éteint.

* **Test réalisé :** Tentative de création d'un nouvel attribut dans le schéma via l'outil `ADSI Edit` depuis le serveur secondaire (`SRV-AD-02`).

<img width="582" height="408" alt="Capture d&#39;écran 2025-12-24 122021" src="https://github.com/user-attachments/assets/8945e95f-729b-4ca0-943b-eeafc04aa446" />

> Processus de création d'un nouvel attribut dans le schéma via la console ADSI Edit.

<img width="291" height="205" alt="Capture d&#39;écran 2025-12-24 122129" src="https://github.com/user-attachments/assets/e339e9b2-e1ef-4b38-905f-ffa99d1125ba" />
<img width="293" height="204" alt="Capture d&#39;écran 2025-12-24 122139" src="https://github.com/user-attachments/assets/5a0d0fa5-964d-45e7-b8ee-403db5f55fcd" />
<img width="292" height="203" alt="Capture d&#39;écran 2025-12-24 122159" src="https://github.com/user-attachments/assets/b67f2228-de38-478a-98d2-e9e366d7bae7" />
<img width="292" height="204" alt="Capture d&#39;écran 2025-12-24 122218" src="https://github.com/user-attachments/assets/d2d17e99-cc18-4173-878b-c47f2736c279" />
<img width="293" height="205" alt="Capture d&#39;écran 2025-12-24 122239" src="https://github.com/user-attachments/assets/80c8c476-4274-4d50-9b97-b4c83ed5692a" />
<img width="291" height="204" alt="Capture d&#39;écran 2025-12-24 122300" src="https://github.com/user-attachments/assets/e53126a8-ea07-4747-a7b3-82f9eb84a37f" />
<img width="290" height="204" alt="Capture d&#39;écran 2025-12-24 122321" src="https://github.com/user-attachments/assets/964ea41a-7078-404b-b799-4018ec7955b3" />

> Configuration des paramètres (Common-Name, Syntax, OID) avant la validation

**Observation :**
L'opération échoue avec un code d'erreur, indiquant que le serveur ne peut pas contacter le maître pour valider l'écriture.

<img width="925" height="524" alt="image" src="https://github.com/user-attachments/assets/dfede03f-8a69-4168-9437-146cf9aeac56" />


> Échec de l'opération d'écriture dans le schéma (Erreur 0x57). Le serveur secondaire ne peut pas contacter le Maître de Schéma (SRV-AD-01 étant éteint), l'architecture est donc verrouillée en lecture seule

**Réponse aux questions :**

* **Que voit-on ?** Une erreur bloquante empêchant la création de l'objet.


* **Pourquoi ?** ADSI Edit s'est connecté au DC disponible (probablement SRV-AD-02 puisque l'autre est éteint).
                 SRV-AD-02 a reçu une demande de création, mais il a réalisé qu'il n'était pas le maître du schéma. Au lieu de simplement dire "Non", il a renvoyé une "référence" (referral) vers le serveur qu'il pense être le vrai maître (le SRV-AD-01 éteint). Comme ce serveur est injoignable, l'opération échoue avec ce code d'erreur car ADSI Edit ne trouve personne au bout de la référence pour valider l'écriture.

---

### 2.2 Le Maître d'Attribution des Noms (Domain Naming Master)

#### 2.2.1

**Rôle :** Il contrôle l'ajout et la suppression de domaines dans la forêt, ainsi que l'ajout de relations d'approbation.

* **Scénario de panne :** Le serveur maître (`SRV-AD-01`) est éteint.


* **Test réalisé :** Ouverture de la console "Domaines et approbations Active Directory" pour tenter des modifications structurelles.

<img width="585" height="405" alt="Capture d&#39;écran 2025-12-24 122945" src="https://github.com/user-attachments/assets/fcdaef44-d1d0-4e1e-b95a-79386b4bce52" />

> Tentative d'ajout d'un suffixe UPN. Bien que l'interface permette parfois la saisie locale, la validation globale au niveau de la forêt est compromise sans le Maître de Nommage.

<img width="588" height="404" alt="Capture d&#39;écran 2025-12-24 123154" src="https://github.com/user-attachments/assets/6ce5c7de-a2dd-4d34-94ea-25c394cd05f6" />

> La modification du niveau fonctionnel du domaine (Raise Functional Level) requiert impérativement le PDC et le Maître de Nommage pour coordonner le changement sur tous les contrôleurs.

**Observation :**
Dès l'ouverture de l'outil, un message d'avertissement apparaît signalant que le Contrôleur de Domaine Principal (PDC) et les maîtres d'infrastructure ne sont pas joignables.

<img width="785" height="499" alt="Capture d&#39;écran 2025-12-24 122711" src="https://github.com/user-attachments/assets/c6cc2eeb-591a-4e2b-82ea-e71d293ace63" />

> *Avertissement indiquant l'impossibilité de contacter le PDC et de modifier les informations de confiance.*

**Réponse aux questions :**

* **Que voit-on ?** L'outil prévient immédiatement que les modifications seront limitées ou impossibles.

* **Pourquoi cela échoue ?** L'ajout d'un domaine est une opération critique qui nécessite une validation unique pour éviter les doublons de noms dans la forêt. Sans le maître, l'architecture est figée.

#### 2.2.2 Test de suppression d'un domaine enfant sans Maître de Nommage

**Objectif :** Vérifier l'impossibilité de retirer proprement un domaine de la forêt si le Maître d'Attribution des Noms est hors ligne.

* **Scénario de panne :** Le contrôleur de domaine racine `SRV-AD-01` (détenteur des rôles FSMO de la forêt) est volontairement éteint sur l'hyperviseur Proxmox.
* **Test réalisé :** Tentative de rétrogradation (demotion) du contrôleur de domaine `SRV-AD-CHILD` pour supprimer le sous-domaine `child.ad.group24.ephec.be`.

**Étapes de la manipulation :**

**1. État initial de l'infrastructure**
On observe sur l'interface Proxmox que la VM **102 (SRV-AD-01)** est éteinte, tandis que la VM **104 (SRV-AD-CHILD)** est active.

**2. Lancement de la rétrogradation et premier blocage**
Lors du lancement de l'assistant de configuration des services AD DS, le système signale immédiatement qu'aucun autre contrôleur de domaine n'a pu être contacté.

<img width="1043" height="763" alt="Capture d&#39;écran 2026-01-11 191129" src="https://github.com/user-attachments/assets/f36cf599-998d-4b9c-9ee8-c1b315ba3ce9" />

> **Note cruciale :** Pour que le test soit probant, la case **"Force the removal of this domain controller"** n'est **pas** cochée, afin de tenter une sortie "propre" qui nécessite l'approbation de la forêt.

**3. Avertissements sur les rôles locaux**
L'assistant prévient que le serveur héberge actuellement le serveur DNS et le Catalogue Global. La case **"Proceed with removal"** est cochée pour continuer la procédure.

<img width="1043" height="763" alt="Capture d&#39;écran 2026-01-11 191129" src="https://github.com/user-attachments/assets/505c7265-f8b4-4c32-99f1-9229e245e7e3" />

**4. Options de suppression des partitions**
Il est demandé de confirmer la suppression de la zone DNS et des partitions d'application spécifiques au domaine enfant.

<img width="1028" height="764" alt="Capture d&#39;écran 2026-01-11 191658" src="https://github.com/user-attachments/assets/47ea8282-fa81-4dd3-8778-9f1f7578b6ca" />

**5. Sécurisation du compte local**
Puisque le serveur ne sera plus un contrôleur de domaine, un nouveau mot de passe pour l'administrateur local de la machine est défini.

<img width="1030" height="760" alt="Capture d&#39;écran 2026-01-11 191704" src="https://github.com/user-attachments/assets/19ed5126-b201-4ab6-8198-d8fb146d89fd" />

**6. Récapitulatif et déclenchement**
L'écran de révision confirme que le serveur redeviendra un simple membre du domaine avant la suppression finale du rôle. On clique alors sur **"Demote"**.

<img width="1032" height="759" alt="Capture d&#39;écran 2026-01-11 191736" src="https://github.com/user-attachments/assets/0a704b38-dfcc-4d25-8372-518aa3a7e1d5" />

---

#### **Observation de l'échec final :**

Après une tentative de contact avec la forêt, une erreur critique apparaît : **"An error occurred when demoting the Active Directory domain controller"**.

<img width="1024" height="756" alt="Capture d&#39;écran 2026-01-11 192004" src="https://github.com/user-attachments/assets/326ab9af-2554-433b-bab7-c7617100db95" />

> *L'erreur indique qu'un changement de rôle est en cours ou qu'un redémarrage est nécessaire. En réalité, l'assistant est resté bloqué car il n'a jamais reçu de réponse du Maître de Nommage pour valider le retrait du domaine de l'annuaire de la forêt.*

---

#### **Réponse aux questions :**

* **Que voit-on ?** L'assistant de rétrogradation tourne à vide pendant un long moment avant d'afficher un bandeau rouge d'erreur technique. Le serveur reste dans un état hybride ("limbo") où il n'a pas pu finaliser sa sortie.

* **Pourquoi cela échoue ?** La suppression d'un domaine (ou d'un sous-domaine) est une modification structurelle de la partition de configuration de la forêt. Le **Domain Naming Master** est le seul autorisé à signer cette suppression pour garantir qu'il ne reste aucun orphelin DNS ou de confiance. Sans lui, la forêt "verrouille" sa structure pour éviter toute corruption de l'annuaire global.

---

## 3. Tests de Résilience : Rôles de Domaine

Ces rôles sont uniques au sein de chaque domaine (ici `ad.group24...`).

### 3.1. Le Maître RID (RID Master)

**Rôle :** Il distribue des blocs d'identifiants de sécurité (Pools RID) aux autres contrôleurs de domaine pour qu'ils puissent créer de nouveaux objets (utilisateurs, ordinateurs) avec un SID unique .

* **Scénario de panne :** Le serveur maître (`SRV-AD-01`) est éteint.
* **Test réalisé :** Création de plusieurs utilisateurs (`UserTest1`, `UserTest2`) sur le serveur secondaire (`SRV-AD-02`).

<img width="1020" height="724" alt="Capture d&#39;écran 2025-12-24 124122" src="https://github.com/user-attachments/assets/6832f7f7-d408-4e93-96ce-ac993a8956e3" />

> Les utilisateurs UserTest1 et UserTest2 ont été créés avec succès malgré la panne du serveur principal. Cela s'explique par le pool de RID (identifiants) stocké localement sur le serveur secondaire.

**Observation :**
La création des utilisateurs fonctionne parfaitement et est immédiate, aucune erreur n'est apparue.

> **[Insérer ici ton image : image_63b2e3.png]**
> *Légende : Les utilisateurs UserTest1 et UserTest2 ont été créés avec succès malgré la panne du maître.*

**Réponse aux questions :**

* **Que voit-on ?** La création d'objets continue de fonctionner.
* **Pourquoi cela ne plante pas ?** Le RID Master ne délivre pas les IDs un par un. Il alloue des blocs entiers (environ 500 RIDs) à l'avance. Tant que le serveur secondaire possède des RIDs en stock dans son "Pool local", il est autonome. La panne ne deviendrait critique qu'après l'épuisement de ce stock.

---

### 3.2. L'Émulateur PDC (PDC Emulator)

**Rôle :** C'est le rôle le plus sollicité. Il agit comme "Serveur de Temps" (Time Server) de référence pour tout le réseau et gère en priorité les changements de mots de passe et les verrouillages de comptes .

* **Scénario de panne :** Le serveur maître (`SRV-AD-01`) est éteint.
* **Test réalisé :**
1. Tentative de synchronisation de l'horloge via la commande `w32tm /resync`.
2. Changement d'un mot de passe utilisateur.

<img width="1021" height="689" alt="Capture d&#39;écran 2025-12-24 124604" src="https://github.com/user-attachments/assets/fec95374-6c70-4e74-8aa8-62db33fb2eeb" />

> Le changement de mot de passe a réussi, confirmant que le serveur secondaire peut traiter la demande localement, bien que la propagation prioritaire (gérée par le PDC) soit absente.

<img width="784" height="145" alt="Capture d&#39;écran 2025-12-24 124734" src="https://github.com/user-attachments/assets/19a0719b-7a26-446e-bfd0-83c09b30e180" />

> La commande w32tm /resync échoue car aucune source de temps n'est disponible. Le PDC, qui sert d'horloge de référence pour le domaine ("Grand Maître de temps"), est inaccessible.


**Observation :**
La synchronisation de temps échoue totalement avec le message "No time data was available". Le changement de mot de passe fonctionne, mais avec une latence perceptible.

**Réponse aux questions :**

* **Impact :** Sans PDC, les horloges des machines vont progressivement se désynchroniser (dérive), ce qui peut casser l'authentification Kerberos (qui tolère max 5 min d'écart).
* **Mots de passe :** Si un utilisateur change son mot de passe sur un site distant, l'information ne remonte pas immédiatement au centre. Si l'utilisateur tente de se connecter ailleurs juste après, il risque un refus d'accès ("Mot de passe incorrect") car le serveur local ne peut pas interroger le PDC pour vérifier si un changement récent a eu lieu.

---

### 3.3. Le Maître d'Infrastructure (Infrastructure Master)

**Rôle :** Il est responsable de la mise à jour des références d'objets ("Fantômes") lorsqu'ils proviennent d'un autre domaine (ex: un utilisateur du domaine Enfant membre d'un groupe du domaine Racine) .

* **Scénario de panne :** Le serveur maître (`SRV-AD-01`) est éteint.
* **Mise en situation :**
1. Création d'un domaine enfant dans SRV-AD-CHILD (`child.ad.group24...`).

<img width="517" height="386" alt="Capture d&#39;écran 2025-12-24 142012" src="https://github.com/user-attachments/assets/ed62fa29-45a8-4fba-a3ac-cdcaad934fb7" />
<img width="861" height="539" alt="Capture d&#39;écran 2025-12-24 142557" src="https://github.com/user-attachments/assets/3f234118-b2e5-438e-b95c-f28935f363ed" />


> Déploiement du nouveau domaine enfant `child.ad.group24.ephec.be` en utilisant les crédentials complets de l'administrateur de la forêt.

#### 2. Ajout de l'utilisateur `UserTest3` (du domaine enfant) dans un groupe du domaine racine sur `SRV-AD-02`.

<img width="550" height="346" alt="Capture d&#39;écran 2025-12-24 145625" src="https://github.com/user-attachments/assets/09a56a30-6ca8-473f-9c88-30ab65320af0" />

> Création du groupe Groupe_Infra_Local en **domaine local** pour qu'il puisse accéder au sous domaine **child**

<img width="627" height="344" alt="Capture d&#39;écran 2025-12-24 145714" src="https://github.com/user-attachments/assets/244d78fb-07b1-4c9b-99a2-7be498f63d1b" />

> dans members > Add > locations trouver le sous domaine **child**

<img width="598" height="346" alt="Capture d&#39;écran 2025-12-24 145834" src="https://github.com/user-attachments/assets/316a68f7-2390-4d7b-9258-198237de6711" />

> Ajouter le User tantot créer "UserTest3 dans le groupe qu'on vient de créer"

<img width="550" height="344" alt="Capture d&#39;écran 2025-12-24 145914" src="https://github.com/user-attachments/assets/7155a5c3-738d-41e8-b518-a8c3c4fb7c0c" />

> Et voilà on a alors fait le liens inter-domaine entre child et le domaine parent

#### 3. Coupure du maître.

> consiste simplement à chutdown la machine SRV-AD-01

#### 4. Renommage de l'utilisateur en `UserTest3_MODIF` dans le domaine enfant.

<img width="562" height="359" alt="Capture d&#39;écran 2025-12-24 150211" src="https://github.com/user-attachments/assets/9ead5843-7f71-49b4-96f6-c273a06289b4" />

> Modification du nom de l'utilisateur (UserTest3 -> UserTest3_MODIF) sur le contrôleur enfant, pendant que le Maître d'Infrastructure du domaine racine est éteint.

* **Test réalisé :** Vérification du nom du membre dans le groupe sur le serveur racine.

**Observation :**
Le nom de l'utilisateur ne se met pas à jour dans le groupe du domaine racine (il reste à l'ancien nom). En tentant d'ouvrir les propriétés du membre, une erreur survient car le lien est rompu.

<img width="580" height="345" alt="Capture d&#39;écran 2025-12-24 150429" src="https://github.com/user-attachments/assets/df24fcfc-9956-443f-ac06-e5c18b171f0a" />

> En cliquant sur l'objet fantôme, une erreur 'Directory object not found' apparaît. Sans le Maître d'Infrastructure, le lien entre l'objet du domaine racine et l'objet réel du domaine enfant est rompu."

**Réponse aux questions :**

* **Que voit-on ?** Une incohérence des données entre les domaines.
* **Pourquoi ?** Le serveur racine ne sait pas "traduire" le changement d'identité effectué dans le sous-domaine car le traducteur (Infrastructure Master) est absent.

---

## 4. Basculement des Rôles (Failover) et Conclusion

Pour restaurer une situation saine ou effectuer une maintenance, il est nécessaire de déplacer les rôles vers un contrôleur sain .

### 4.1. Transfert de Rôles

Nous avons procédé au transfert des rôles **RID**, **PDC** et **Infrastructure** vers le serveur secondaire `SRV-AD-02`.

* **Procédure :** Console "Utilisateurs et ordinateurs Active Directory" > Clic droit sur le domaine > Maîtres d'opérations > Bouton "Change".

<img width="511" height="355" alt="Capture d&#39;écran 2025-12-24 151909" src="https://github.com/user-attachments/assets/6978601a-44cb-470b-bc07-364b19df6262" />
<img width="507" height="356" alt="Capture d&#39;écran 2025-12-24 152213" src="https://github.com/user-attachments/assets/6e1155b7-e842-4198-b4dc-f84c7aa11c53" />

> Procédure de transfert volontaire des rôles (Maintenance). Déplacement des rôles RID, PDC et Infrastructure depuis le serveur 01 vers le serveur 02.


* **Résultat :** `SRV-AD-02` est devenu le nouveau maître opérationnel pour le domaine.

<img width="753" height="427" alt="Capture d&#39;écran 2025-12-24 152641" src="https://github.com/user-attachments/assets/bf7c9670-ae7b-44ab-9bb3-17a2ee35d75f" />

> Validation finale : La commande `netdom query fsmo` confirme la nouvelle répartition des rôles. SRV-AD-01 conserve la gestion de la Forêt (Schema, Naming), tandis que SRV-AD-02 gère désormais les opérations du Domaine (RID, PDC, Infra).

### 4.2. Stratégies de Résilience (Réponse aux questions finales)

1. Impacts des pannes:

* *PDC/RID :* Impact opérationnel fort (temps, mots de passe, création d'objets à long terme).
* *Schema/Naming :* Impact faible au quotidien (bloque uniquement les modifications d'architecture).
* *Infrastructure :* Impact moyen (incohérences inter-domaines).

2. Stratégies d'atténuation:


* **Redondance :** Toujours avoir au moins 2 Contrôleurs de Domaine.
* **Répartition :** Ne pas mettre tous les rôles sur le même serveur (ex: séparer les rôles Forêt et Domaine comme fait à la fin du labo).
* **Surveillance :** Monitorer le service de temps (NTP) et la réplication AD pour détecter la panne du PDC rapidement.

---


## 5. Dépannage et Résolution de Problèmes(Troubleshooting)

Cette section documente les obstacles techniques rencontrés lors de la mise en place de l'infrastructure et les solutions appliquées.
### 5.1. Impossible de renommer le serveur via les Paramètres

* **Symptôme** : Lors de la préparation de la machine **SRV-AD-02**, une erreur **"Sorry, your PC name can't be changed"** apparaissait via l'interface moderne de Windows.

<img width="871" height="435" alt="Capture d&#39;écran 2025-12-24 113548" src="https://github.com/user-attachments/assets/28846caa-40a2-45a2-8ada-13c632d91097" />

> Erreur généré lors de la tentative de renommage windows>systeme renommer ce pc.

* **Cause** : Problème de permissions ou de connectivité momentanée avec le contrôleur de domaine principal via l'application Paramètres.

* **Solution** : Utilisation de la méthode héritée via l'exécutable `sysdm.cpl` (Propriétés Système classiques) et vérification que le DNS pointait bien vers **SRV-AD-01 ALLUME**.

### 5.2. Échec de la promotion du Domaine Enfant (Authentification)

* **Symptôme** : Lors de la création du domaine `child.ad.group24...`, l'assistant renvoyait l'erreur **"Encountered an error contacting domain... The user name or password is incorrect"**, même avec le mot de passe juste.

<img width="857" height="712" alt="Capture d&#39;écran 2025-12-24 135938" src="https://github.com/user-attachments/assets/8acb6b11-6e02-4b1b-a3d8-9148564bb0ef" />

> Échec de l'authentification avec le format NetBIOS court.

* **Cause** : L'utilisation du format court (NetBIOS) pour le nom d'utilisateur (ex: **AD\Administrator**) a posé un problème de résolution de nom ou d'ambiguïté pour le nouveau serveur hors-domaine.

* **Solution** : Utilisation du format **UPN** (User Principal Name) complet : `**Administrator@ad.group24.ephec.be**` . Cela a permis une identification précise du compte administrateur de la forêt.

### 5.3. Impossible d'ajouter un membre d'un autre domaine (Group Scope)

* **Symptôme** : Sur le serveur racine (**SRV-AD-02**), lors de la tentative d'ajout de l'utilisateur UserTest3 (du domaine enfant) dans un groupe, le domaine enfant n'apparaissait pas dans la liste des "Locations" (Emplacements).

<img width="1057" height="521" alt="Capture d&#39;écran 2025-12-24 145304" src="https://github.com/user-attachments/assets/c8313a24-e6e6-419f-ab96-acf91d7cd06d" />

> groupe créer en global ne trouvant pas son sous domaine child

* **Cause** : Le groupe créé initialement était de type **Global**. Or, un Groupe Global ne peut contenir que des membres de son propre domaine.

* **Solution** : Suppression du groupe et création d'un nouveau groupe avec l'étendue **Domaine Local** (Domain Local). Ce type de groupe permet d'inclure des principaux de sécurité provenant de n'importe quel domaine de la forêt.

 
## Membres du groupe :

   - DIALLO Alhssanesanée (Hassan-Mumu) 
   - ARENS Benjamin (Toruke)
   - MAYALA-LUNEKO Loyde (Loyde07)
   - BOUZIANI Rajae (RajaeBou)