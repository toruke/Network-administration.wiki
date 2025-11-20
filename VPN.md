### introduction 
ici je fait un petit document pour expliquer la mise en place d'un vpn sur les serveurs proxmox de l'ephec je suis la documentation de pa : https://github.com/Simon-Fontaine/ADMIN-3-G21/wiki/VPN-setup

se qu'on fait exactement enfait c'est mettre en place un accès a distance avec un serveur *OpenVPN*  sur le pfsense de l'ephec

donc ont doit se connecter au serveur de l'ecole avec l'adress ip : `193.190.65.82:33895
puis aller sur l'interface pfsense pour crée des certificat:

## Certificat 
les certificat permet d'authentifier (*revoir j'ai pas bien compris ici*)

### Create a Certificate Authority

Path: System → Certificates → Authorities → +Add.
- Descriptive name: openvpn.
- Common Name: openvpn-ca.
- Country Code: BE.

### Create the Server Certificate

Path: System → Certificates → Certificates → +Add/Sign (do not edit the GUI default HTTPS cert).

- Descriptive name: OpenVPN-Server.
- Certificate authority: previously created openvpn-ca.
- Common Name: openvpn.local.
- Type: Server Certificate.
- Subject Alternative Names: openvpn.local.

### Create a Revocation List (CRL)

Path: System → Certificates → Revocation → +Add.

- Certificate Authority: openvpn-ca.
- Descriptive name: openvpn-crl.

### Create the VPN User

Path: System → User Manager → +Add.

- Username: your user’s name.
- Password: strong secret; minimum 20 characters as per project policy (you may set a temporary weak password for initial tests, then change).
- Check “Create a user certificate”.
    - Descriptive name: openvpn-user-cert.
    - CA: openvpn-ca.

### Install Client Export Utility

Path: System → Package Manager → Available Packages → search “openvpn-client-export” → Install.

- Provides platform-specific and inline .ovpn exports for created users.
### Create the OpenVPN Server

Path: VPN → OpenVPN → Servers → +Add.

- Description: OpenVPN-RA-SSL-UserAuth.
- Server mode: Remote Access (SSL/TLS + User Auth).
- Peer Certificate Authority: openvpn-ca.
- Certificate Revocation List: openvpn-crl.
- Protocol/Port: UDP/1194 or your policy; later, client file will point to port 119GID.
- Server Certificate: OpenVPN-Server (not GUI default, not user cert).
- IPv4 Tunnel Network: 192.168.2GID.0/24.
- IPv4 Local network(s): 172.31.0.0/16, 10.GID.0.0/24.
- Concurrent connections: as needed.
- Allow duplicate connections: enabled.

### configure minimum firewall Rules
!!!! ATTENTION IL FAUT DESACTIVER DANS L'INTERFACE WAN LE BLOCK PRIVATE NETWORK & BLOCK BOGON NETWORK !!!!

interfaces -> WAN

<img width="auto" height="auto" alt="Pasted image 20251117214610" src="https://github.com/user-attachments/assets/49545303-1c1b-42b6-8270-83788361d590" />

add rule for wan and for OpenVPN

<img width="auto" height="auto" alt="Pasted image 20251117215246" src="https://github.com/user-attachments/assets/aa1455ba-32b9-4f5b-a10b-700a55b3adf7" />

<img width="auto" height="auto" alt="Pasted image 20251117215253" src="https://github.com/user-attachments/assets/5115aacf-5582-41c0-86e5-960b6c42d3b4" />


- OpenVPN tab: allow traffic from OpenVPN net to required internal VLANs (OPT2, OPT3, etc.) per least privilege
- WAN tab: allow inbound UDP to the chosen port
- EPHEC access note: to permit VPN access from EPHEC, disable “Block private networks and loopback addresses” and “Block bogon networks” on the WAN interface as required by that upstream environment; re-enable if not needed later for security hygiene.

### Export User Configuration

Path: VPN → OpenVPN → Client Export.

- If setup is correct, the user appears at the bottom of the page.
- Export “Inline configuration (most clients)” for simplicity; this bundles keys and certs in one .ovpn file.

### Edit Client Profile Remote Line

- Open the exported .ovpn file.
- Find: remote 172.31.90.GID 1194 udp4.
- Change to: remote 193.190.65.82 119GID udp4 (matches your public IP and per-group port).

