# Lab Report 4: Active Directory & FSMO Roles

## 1. Introduction and Architecture

### Objective

The objective of this lab is to understand and manipulate **FSMO** (Flexible Single Master Operations) roles. In an Active Directory architecture, although most operations are "Multi-Master" (can be performed on any server), 5 critical tasks are assigned to unique servers to avoid conflicts. We will simulate failures on these master servers to observe the impacts.

### Infrastructure State

To perform these tests, the infrastructure has been extended with a second domain controller (for redundancy) and a child domain (simulating multi-domain environments).

*   **SRV-AD-01:** Root Domain Controller (Initial holder of all 5 FSMO roles).
*   **SRV-AD-02:** Secondary Domain Controller (Used to test operations when SRV-AD-01 is down).
*   **SRV-AD-CHILD:** Controller for the child domain `child.ad.group24...` (For the Infrastructure Master test).

---

## 2. Resilience Tests: Forest-Wide Roles

These roles are unique for the entire Active Directory Forest.

### 2.1. The Schema Master

**Role:** It is the only server authorized to modify the structure of the Active Directory database (adding classes or attributes, e.g., for installing Exchange).

*   **Failure scenario:** The master server (`SRV-AD-01`) is shut down.
*   **Test performed:** Attempt to create a new attribute in the schema using the `ADSI Edit` tool from the secondary server (`SRV-AD-02`).

<img width="582" height="408" alt="Screenshot 2025-12-24 122021" src="https://github.com/user-attachments/assets/8945e95f-729b-4ca0-943b-eeafc04aa446" />

> Process of creating a new attribute in the schema via the ADSI Edit console.

<img width="291" height="205" alt="Screenshot 2025-12-24 122129" src="https://github.com/user-attachments/assets/e339e9b2-e1ef-4b38-905f-ffa99d1125ba" />
<img width="293" height="204" alt="Screenshot 2025-12-24 122139" src="https://github.com/user-attachments/assets/5a0d0fa5-964d-45e7-b8ee-403db5f55fcd" />
<img width="292" height="203" alt="Screenshot 2025-12-24 122159" src="https://github.com/user-attachments/assets/b67f2228-de38-478a-98d2-e9e366d7bae7" />
<img width="292" height="204" alt="Screenshot 2025-12-24 122218" src="https://github.com/user-attachments/assets/d2d17e99-cc18-4173-878b-c47f2736c279" />
<img width="293" height="205" alt="Screenshot 2025-12-24 122239" src="https://github.com/user-attachments/assets/80c8c476-4274-4d50-9b97-b4c83ed5692a" />
<img width="291" height="204" alt="Screenshot 2025-12-24 122300" src="https://github.com/user-attachments/assets/e53126a8-ea07-4747-a7b3-82f9eb84a37f" />
<img width="290" height="204" alt="Screenshot 2025-12-24 122321" src="https://github.com/user-attachments/assets/964ea41a-7078-404b-b799-4018ec7955b3" />

> Configuration of parameters (Common-Name, Syntax, OID) before validation.

**Observation:**
The operation fails with an error code, indicating that the server cannot contact the master to validate the write.

<img width="579" height="407" alt="Screenshot 2025-12-24 122344" src="https://github.com/user-attachments/assets/19eb62fa-5192-4754-b44f-7b6286def6ae" />

> Failure of the write operation to the schema (Error 0x57). The secondary server cannot contact the Schema Master (SRV-AD-01 is down), therefore the architecture is locked in read-only mode.

**Answers to questions:**

*   **What do we see?** A blocking error preventing object creation.
*   **Why?** To guarantee the integrity of the directory structure, the schema is locked in "Read-Only" mode as long as the Schema Master is unavailable.

---

### 2.2. The Domain Naming Master

**Role:** It controls the addition and removal of domains within the forest, as well as the addition of trust relationships.

*   **Failure scenario:** The master server (`SRV-AD-01`) is shut down.
*   **Test performed:** Opening the "Active Directory Domains and Trusts" console to attempt structural modifications.

<img width="585" height="405" alt="Screenshot 2025-12-24 122945" src="https://github.com/user-attachments/assets/fcdaef44-d1d0-4e1e-b95a-79386b4bce52" />

> Attempt to add a UPN suffix. Although the interface may allow local input, global validation at the forest level is compromised without the Domain Naming Master.

<img width="588" height="404" alt="Screenshot 2025-12-24 123154" src="https://github.com/user-attachments/assets/6ce5c7de-a2dd-4d34-94ea-25c394cd05f6" />

> Raising the Domain Functional Level requires the PDC and the Domain Naming Master to coordinate the change across all domain controllers.

#### **Observation:**
Upon opening the tool, a warning message appears indicating that the Primary Domain Controller (PDC) and the infrastructure masters are unreachable.

<img width="785" height="499" alt="Screenshot 2025-12-24 122711" src="https://github.com/user-attachments/assets/c6cc2eeb-591a-4e2b-82ea-e71d293ace63" />

> *Warning indicating the inability to contact the PDC and modify trust information.*

#### **Answers to questions:**

*   **What do we see?** The tool immediately warns that modifications will be limited or impossible.
*   **Why does it fail?** Adding a domain is a critical operation that requires unique validation to avoid duplicate names within the forest. Without the master, the architecture is frozen.

---

## 3. Resilience Tests: Domain-Wide Roles

These roles are unique within each domain (here `ad.group24...`).

### 3.1. The RID Master

**Role:** It distributes blocks of Security Identifiers (RID Pools) to other domain controllers so they can create new objects (users, computers) with a unique SID.

*   **Failure scenario:** The master server (`SRV-AD-01`) is shut down.
*   **Test performed:** Creation of several users (`UserTest1`, `UserTest2`) on the secondary server (`SRV-AD-02`).

<img width="1020" height="724" alt="Screenshot 2025-12-24 124122" src="https://github.com/user-attachments/assets/6832f7f7-d408-4e93-96ce-ac993a8956e3" />

> Users UserTest1 and UserTest2 were created successfully despite the failure of the primary server. This is explained by the pool of RIDs (identifiers) stored locally on the secondary server.

**Observation:**
User creation works perfectly and is immediate, no errors appeared.

> **[Insert your image here: image_63b2e3.png]**
> *Caption: Users UserTest1 and UserTest2 were created successfully despite the master being down.*

**Answers to questions:**

*   **What do we see?** Object creation continues to function.
*   **Why doesn't it crash?** The RID Master does not deliver IDs one by one. It allocates entire blocks (approximately 500 RIDs) in advance. As long as the secondary server has RIDs in stock in its "local pool", it is autonomous. Failure would only become critical after this stock is depleted.

---

### 3.2. The PDC Emulator

**Role:** This is the most utilized role. It acts as the reference "Time Server" for the entire network and handles password changes and account lockouts with priority.

*   **Failure scenario:** The master server (`SRV-AD-01`) is shut down.
*   **Test performed:**
    1. Attempt to synchronize the clock using the command `w32tm /resync`.
    2. Changing a user password.

<img width="1021" height="689" alt="Screenshot 2025-12-24 124604" src="https://github.com/user-attachments/assets/fec95374-6c70-4e74-8aa8-62db33fb2eeb" />

> The password change succeeded, confirming that the secondary server can process the request locally, although the priority propagation (managed by the PDC) is absent.

<img width="784" height="145" alt="Screenshot 2025-12-24 124734" src="https://github.com/user-attachments/assets/19a0719b-7a26-446e-bfd0-83c09b30e180" />

> The `w32tm /resync` command fails because no time source is available. The PDC, which serves as the time reference for the domain ("Time Master"), is inaccessible.

**Observation:**
Time synchronization fails completely with the message "No time data was available". Password change works, but with a noticeable latency.

**Answers to questions:**

*   **Impact:** Without the PDC, machine clocks will gradually desynchronize (drift), which can break Kerberos authentication (which tolerates a max 5 min difference).
*   **Passwords:** If a user changes their password at a remote site, the information does not immediately propagate back to the central hub. If the user attempts to log in elsewhere shortly after, they risk an access denial ("Incorrect password") because the local server cannot query the PDC to check if a recent change occurred.

---

### 3.3. The Infrastructure Master

**Role:** It is responsible for updating object references ("Phantoms") when they originate from another domain (e.g., a user from the Child domain who is a member of a group in the Root domain).

*   **Failure scenario:** The master server (`SRV-AD-01`) is shut down.
*   **Scenario setup:**
    1. Creation of a child domain on SRV-AD-CHILD (`child.ad.group24...`).

<img width="517" height="386" alt="Screenshot 2025-12-24 142012" src="https://github.com/user-attachments/assets/ed62fa29-45a8-4fba-a3ac-cdcaad934fb7" />
<img width="861" height="539" alt="Screenshot 2025-12-24 142557" src="https://github.com/user-attachments/assets/3f234118-b2e5-438e-b95c-f28935f363ed" />

> Deployment of the new child domain `child.ad.group24.ephec.be` using the full credentials of the forest administrator.

#### 2. Adding the user `UserTest3` (from the child domain) to a group in the root domain on `SRV-AD-02`.

<img width="550" height="346" alt="Screenshot 2025-12-24 145625" src="https://github.com/user-attachments/assets/09a56a30-6ca8-473f-9c88-30ab65320af0" />

> Creation of the group Groupe_Infra_Local as a **domain local** group so it can access the **child** subdomain.

<img width="627" height="344" alt="Screenshot 2025-12-24 145714" src="https://github.com/user-attachments/assets/244d78fb-07b1-4c9b-99a2-7be498f63d1b" />

> In members > Add > Locations, find the **child** subdomain.

<img width="598" height="346" alt="Screenshot 2025-12-24 145834" src="https://github.com/user-attachments/assets/316a68f7-2390-4d7b-9258-198237de6711" />

> Add the previously created "UserTest3" to the group we just created.

<img width="550" height="344" alt="Screenshot 2025-12-24 145914" src="https://github.com/user-attachments/assets/7155a5c3-738d-41e8-b518-a8c3c4fb7c0c" />

> And there we have established the inter-domain link between child and the parent domain.

#### 3. Shutting down the master.

> Simply consists of shutting down the SRV-AD-01 machine.

#### 4. Renaming the user to `UserTest3_MODIF` in the child domain.

<img width="562" height="359" alt="Screenshot 2025-12-24 150211" src="https://github.com/user-attachments/assets/9ead5843-7f71-49b4-96f6-c273a06289b4" />

> Modifying the user's name (UserTest3 -> UserTest3_MODIF) on the child domain controller, while the Infrastructure Master of the root domain is down.

*   **Test performed:** Verification of the member name in the group on the root server.

**Observation:**
The user's name does not update in the group of the root domain (it remains the old name). When trying to open the member's properties, an error occurs because the link is broken.

<img width="580" height="345" alt="Screenshot 2025-12-24 150429" src="https://github.com/user-attachments/assets/df24fcfc-9956-443f-ac06-e5c18b171f0a" />

> Clicking on the phantom object triggers a 'Directory object not found' error. Without the Infrastructure Master, the link between the object in the root domain and the real object in the child domain is broken.

**Answers to questions:**

*   **What do we see?** Inconsistent data between domains.
*   **Why?** The root server cannot "translate" the identity change made in the subdomain because the translator (Infrastructure Master) is absent.

---

## 4. Role Failover and Conclusion

To restore a healthy state or perform maintenance, it is necessary to move the roles to a healthy controller.

### 4.1. Role Transfer

We proceeded to transfer the **RID**, **PDC**, and **Infrastructure** roles to the secondary server `SRV-AD-02`.

*   **Procedure:** "Active Directory Users and Computers" console > Right-click on the domain > Operations Masters > "Change" button.

<img width="511" height="355" alt="Screenshot 2025-12-24 151909" src="https://github.com/user-attachments/assets/6978601a-44cb-470b-bc07-364b19df6262" />
<img width="507" height="356" alt="Screenshot 2025-12-24 152213" src="https://github.com/user-attachments/assets/6e1155b7-e842-4198-b4dc-f84c7aa11c53" />

> Procedure for voluntary role transfer (Maintenance). Moving the RID, PDC, and Infrastructure roles from server 01 to server 02.

*   **Result:** `SRV-AD-02` became the new operational master for the domain.

<img width="753" height="427" alt="Screenshot 2025-12-24 152641" src="https://github.com/user-attachments/assets/bf7c9670-ae7b-44ab-9bb3-17a2ee35d75f" />

> Final validation: The `netdom query fsmo` command confirms the new role distribution. SRV-AD-01 retains Forest management (Schema, Naming), while SRV-AD-02 now manages Domain operations (RID, PDC, Infra).

### 4.2. Resilience Strategies (Answers to final questions)

1.  Impact of Failures:
    *   *PDC/RID:* High operational impact (time, passwords, long-term object creation).
    *   *Schema/Naming:* Low daily impact (only blocks architectural modifications).
    *   *Infrastructure:* Medium impact (cross-domain inconsistencies).

2.  Mitigation Strategies:
    *   **Redundancy:** Always have at least 2 Domain Controllers.
    *   **Distribution:** Do not place all roles on the same server (e.g., separate Forest and Domain roles as done at the end of the lab).
    *   **Monitoring:** Monitor the time service (NTP) and AD replication to quickly detect PDC failure.

---

## 5. Troubleshooting and Problem Resolution

This section documents the technical obstacles encountered during the setup of the infrastructure and the solutions applied.

### 5.1. Unable to Rename the Server via Settings

*   **Symptom:** While preparing the **SRV-AD-02** machine, an error **"Sorry, your PC name can't be changed"** appeared via Windows' modern Settings interface.

<img width="871" height="435" alt="Capture d&#39;écran 2025-12-24 113548" src="https://github.com/user-attachments/assets/28846caa-40a2-45a2-8ada-13c632d91097" />

> Error generated during the Windows rename attempt via Settings > System > Rename this PC.


*   **Cause:** Permission issues or temporary connectivity problems with the primary domain controller via the Settings app.

*   **Solution:** Use of the legacy method via the `sysdm.cpl` executable (classic System Properties) and verification that DNS was correctly pointing to **SRV-AD-01 (ON)**.

### 5.2. Failure to Promote the Child Domain (Authentication)

*   **Symptom:** During the creation of the `child.ad.group24...` domain, the wizard returned the error **"Encountered an error contacting domain... The user name or password is incorrect"**, even with the correct password.

<img width="857" height="712" alt="Capture d&#39;écran 2025-12-24 135938" src="https://github.com/user-attachments/assets/8acb6b11-6e02-4b1b-a3d8-9148564bb0ef" />

> Authentication failure using the short NetBIOS format.

*   **Cause:** Using the short (NetBIOS) format for the username (e.g., **AD\Administrator**) caused a name resolution problem or ambiguity for the new out-of-domain server.

*   **Solution:** Use of the complete **UPN** (User Principal Name) format: `**Administrator@ad.group24.ephec.be**`. This allowed for precise identification of the forest administrator account.

### 5.3. Unable to Add a Member from Another Domain (Group Scope)

*   **Symptom:** On the root server (**SRV-AD-02**), when attempting to add user UserTest3 (from the child domain) to a group, the child domain did not appear in the "Locations" list.


<img width="1057" height="521" alt="Capture d&#39;écran 2025-12-24 145304" src="https://github.com/user-attachments/assets/c8313a24-e6e6-419f-ab96-acf91d7cd06d" />

> Group created as Global cannot find its child subdomain.

*   **Cause:** The group initially created was of type **Global**. However, a Global Group can only contain members from its own domain.

*   **Solution:** Deletion of the group and creation of a new group with **Domain Local** scope. This type of group allows the inclusion of security principals from any domain in the forest.

---
## Group Members : 

   - DIALLO Alhssanesanée (Hassan-Mumu) 
   - ARENS Benjamin (Toruke)
   - MAYALA-LUNEKO Loyde (Loyde07)
   - BOUZIANI Rajae (RajaeBou)