# Lab Report 3: Deployment of an Active Directory Infrastructure

## 1. Introduction and Objectives

The objective of this laboratory is to deploy a Windows Domain Controller (Active Directory) in a virtualized environment. This infrastructure enables centralized management of network identities (users) and machines.
We set up two virtual machines:

*   **SRV-AD-01:** The Domain Controller (DC).
*   **WIN-CLT-01:** A workstation member of the domain.

---

## 2. Environment Preparation (Proxmox)

Before installing the machines, it was necessary to prepare the hypervisor's storage and network to accommodate large images (Windows).

### 2.1. Storage Management (ZFS Cleanup)

*   **Action:** Deletion of the existing ZFS volume on local disks and creation of a "Directory" type storage.
*   **Why?** The lab requires storing large ISO images (Windows Server). The default ZFS storage reserved disks for logical volumes, preventing simple storage of ISO files.

*   **Procedure:**
    1.  Select node > Disks > ZFS > Destroy.
    2.  Disks > Directory > Create: New storage named `ISOs`.
    3.  Enable content "ISO image".

### 2.2. Downloading ISOs and Drivers

*   **Action:** Downloading `Windows_Server_2025.iso` and `virtio-win.iso`.
*   **Why?** Proxmox uses KVM. Windows does not natively have drivers for the performant virtual hardware (VirtIO) used by KVM. It is imperative to have the `virtio-win` driver CD.

<img width="1851" height="632" alt="image" src="https://github.com/user-attachments/assets/af906c7d-3e10-4502-8362-c5e92dc26b03" />

---

## 3. Server Installation (SRV-AD-01)

### 3.1. VM Configuration

*   **Resources:** 2 vCPU, 4 GB RAM, 50 GB Disk (Max allowed).
*   **Disk Storage:** Bus `VirtIO Block` for performance.
*   **Network:** Bridge `vmNet` (linked to pfSense firewall).
*   **The Technical Trick:** Adding a **second CD drive** to the hardware (`Hardware`).
    *   Drive 1: Windows installation ISO.
    *   Drive 2: VirtIO drivers ISO.

<img width="1542" height="629" alt="image" src="https://github.com/user-attachments/assets/ac13c85b-9b62-4d19-b59d-f61b65fe8707" />

### 3.2. OS and Driver Installation

During installation, Windows detected no hard drive.

*   **Action:** Load driver (`Load Driver`) from the VirtIO CD (`amd64\2k22`).
*   **Post-Installation:** Installation of the `virtio-win-guest-tools` package to activate the network card and optimize mouse/RAM management.

### 3.3. Static IP Configuration

A server, especially a domain controller, **must never change its IP address**.

*   **IP:** `10.24.0.99` (Example)
*   **Subnet Mask:** `/24`
*   **Gateway:** `10.24.0.254` (pfSense)
*   **DNS:** `127.0.0.1` (Once AD is installed, the server queries itself).
> At the beginning, set to 1.1.1.1, then once AD is configured and functional, set to 127.0.0.1.

---

## 4. Promoting the Domain Controller (AD DS)

### 4.1. Role Installation

Via "Server Manager", installation of the roles:

*   **Active Directory Domain Services (AD DS):** The core system.
*   **DNS:** Essential, as AD relies entirely on domain names.
*   **DHCP:** To distribute IPs to future clients.

### 4.2. Promotion (DCPromo)

*   **Deployment Type:** "Add a new forest" (New forest).
*   **Root Domain Name:** `ad.group24.ephec.be` (Example).
*   **Functional Level:** Windows Server 2025.

<img width="1365" height="539" alt="image" src="https://github.com/user-attachments/assets/58b3a6a6-e723-42d1-b998-913d0ff78c15" />

---

## 5. Directory Structuring (OU, Users, Groups)

Microsoft's default organization (containers `Users`, `Computers`) does not allow efficient application of Group Policies (GPOs).

### 5.1. Creation of Organizational Units (OU)

We created a clean structure:

*   `OU=group4` (Root)
*   `OU=Users`
*   `OU=Groups`
*   `OU=Computers`

### 5.2. Population

*   **User:** Creation of a named account (`firstname.lastname`).
*   **Group:** Creation of the Global group `Students`.
*   **AGDLP Strategy:** Although simple here, we followed the logic of putting Users (A) in a Global Group (G).

<img width="1019" height="722" alt="image" src="https://github.com/user-attachments/assets/125fc3a3-5707-4dc9-ae0f-a2239d43d56d" />

---

## 6. Client Joining to the Domain

### 6.1. DNS Prerequisite (Critical Point)

For the client to find the domain, it must query the correct DNS server.

*   **Action:** Configuration of the client's network card with **Preferred DNS = IP of the AD Server = 10.24.0.99**.

### 6.2. Joining

*   **Action:** System Properties > Change > Member of domain.
*   **Verification:** The computer account appears in AD. We moved it to the previously created `Computers` OU.

<img width="1140" height="753" alt="image" src="https://github.com/user-attachments/assets/42b2f457-1898-4dfa-b93a-c639b8231e6d" />

---

## 7. Management by GPO (Group Policy Objects)

GPOs allow applying mass configurations in a centralized manner.

### 7.1. NTP Configuration (Time)

*   **Objective:** The Kerberos authentication protocol does not tolerate more than 5 minutes of time difference.
*   **GPO:** `Computer Configuration > ... > Windows Time Service`. The client synchronizes with the DC (PDC Emulator).

### 7.2. Password Policy

1.  Go to: **Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy**.
2.  Verify that **Password must meet complexity requirements** is set to **Enabled**.
3.  (Optional) You can adjust **Minimum password length** if desired.

### 7.3. Allow RDP for Students
This is the most important step. By default, only Admins have RDP rights. We will force the addition of the "Students" group into the local "Remote Desktop Users" group on PCs.

1.  Go to: **Computer Configuration > Policies > Windows Settings > Security Settings > Restricted Groups**.
2.  Right-click in the empty area on the right > **Add Group...**.
3.  Click **Browse** and type `Remote Desktop Users` (this is a built-in group). Click "Check Names" and OK.
4.  A window opens with two lists. Look at the bottom one: **"Members of this group"**.
5.  Click **Add...** next to this list.
6.  Search for the **Students** group (the one we created in AD). Confirm.
    *   *This means: "On all PCs, add the Students group to the local group of users authorized for remote desktop."*

<img width="1066" height="817" alt="image" src="https://github.com/user-attachments/assets/8aaac224-0f89-4a97-a18e-dffeb153875c" />

### 7.4. Apply
On your **Windows Client (WIN-CLT-01)**, open a CMD as admin and type:
`gpupdate /force`
Restart the client to be sure everything applies.

---

## Answers to Theoretical Questions

Here are the answers based on the `Active Directory.pdf` file you provided, to complete your report.

**1. What does the acronym "FSMO" mean? Explain briefly.**

    **Meaning:** Flexible Single Master Operations.

    *   **Concept:** Active Directory generally operates in "multi-master" mode (all DCs can write). However, to avoid critical conflicts, 5 specific roles are "single-master": only one DC at a time manages these tasks (such as schema management or the uniqueness of RID identifiers).

**2. What is a GPO? What is its purpose?**

    **Definition:** Group Policy Object.

    **Purpose:** It is a set of configuration rules that allows centralized management of the behavior, security, and environment of domain users and computers (e.g., enforcing a wallpaper, deploying scripts, managing passwords).

**3. Security Groups vs. Distribution Groups and Scope**

    **Difference:**

    *   **Security Group:** Used to assign access rights (permissions) on resources (files, printers).
    *   **Distribution Group:** Used only for email distribution lists (e.g., Exchange), does not manage security.

    **Scopes:**

    *   **Domain Local:** Used to grant rights on a local resource. Can contain members from anywhere in the forest.
    *   **Global:** Used to group users with similar roles in the same domain.
    *   **Universal:** Can contain members from anywhere in the forest and grant rights everywhere, but generates more replication traffic.

---

## 9. Troubleshooting (Problems Encountered and Solutions)

This section details the technical obstacles encountered during the lab and their resolution.

### Problem 1: Unable to Download ISOs on the Hypervisor

*   **Symptom:** Error `Connection timed out` or `Network unreachable` during "Download from URL".
*   **Cause:** The pfSense firewall (configured in Lab 1) was blocking outgoing traffic from the Management (MGM) network, or NAT (Network Address Translation) was not configured for this subnet.
*   **Solution:**
    1.  Set NAT to **Hybrid** mode.
    2.  Add a NAT mapping rule for the `172.31.80.0/24` network.
    3.  Verify firewall rules on the MGM interface.

### Problem 2: Windows VM Stuck on "No bootable device"

*   **Symptom:** Black screen with "Start boot option" on VM startup.
*   **Cause:**
    1.  The Windows ISO was not mounted (only the driver ISO was).
    2.  The boot order prioritized the (empty) hard disk over the CD-ROM.
*   **Solution:** Downloading the correct ISO (`Windows_Server_2025.iso`), mounting it in the CD drive, and modifying the "Boot Order" in the VM options to put the CD first.

### Problem 3: No Network After Windows Installation

*   **Symptom:** Network icon with a crossed-out globe or absence of network card.
*   **Cause:** The `VirtIO` drivers for the Ethernet network card were not installed. Additionally, the VM was connected to the wrong Bridge (`migration` instead of `vmNet`).
*   **Solution:**
    1.  Installation of `virtio-win-guest-tools`.
    2.  Changing the network bridge in Proxmox to `vmNet`.

### Problem 4: Unable to Delete/Move an OU

*   **Symptom:** Message "You do not have sufficient privileges to delete...".
*   **Cause:** Default Active Directory protection ("Protect object from accidental deletion").
*   **Solution:** Enable "Advanced Features" view in ADUC, go to the OU properties (Object tab), and uncheck the protection.

---

## 10. Conclusion

This laboratory allowed validation of the complete setup chain of a Microsoft environment: from the virtual physical layer (Proxmox/VirtIO) to the logical layer (DNS/AD) and management (GPO). Role separation and hierarchical structuring (OU) are key skills acquired for system administration.

---

## Group Members :

   - DIALLO Alhssanesanée (Hassan-Mumu) 
   - ARENS Benjamin (Toruke)
   - MAYALA-LUNEKO Loyde (Loyde07)
   - BOUZIANI Rajae (RajaeBou)