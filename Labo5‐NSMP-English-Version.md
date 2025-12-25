# 1. Setting up the basic infrastructure

## Context and initial choices

For this lab, we deployed LibreNMS on a Proxmox VM. The distribution choice fell on **Ubuntu Server 24.04 LTS** - it's compatible with the requirements, stable, and well-documented by the LibreNMS team.

We avoided Docker this time, preferring a classic package installation. This allows for a better understanding of how everything fits together. The chosen technical stack is standard LEMP:

- **Nginx** as the web server (lighter than Apache for our case)
- **MariaDB** for the database (stores all inventory, alerts, logs)
- **PHP 8.3** with php-fpm for the web interface
- Plus the specific monitoring tools: SNMP, RRDTool for graphs, Python 3...

## Step-by-step installation

### System preparation

First, updating packages and installing all dependencies:

```bash
apt update
apt install acl curl fping git graphviz imagemagick mariadb-client mariadb-server mtr-tiny nginx-full nmap php-cli php-curl php-fpm php-gd php-gmp php-json php-mbstring php-mysql php-snmp php-xml php-zip rrdtool snmp snmpd whois unzip python3-pymysql python3-dotenv python3-redis python3-setuptools python3-systemd python3-pip
```

Critical tools are there: SNMP for communicating with devices, RRDTool for storing metrics, Git for retrieving the source code.

### Creation of dedicated user

Security requires creating a specific application user:

```bash
useradd librenms -d /opt/librenms -M -r -s /bin/bash
```

### Retrieving LibreNMS

We take the latest version directly from GitHub:

```bash
cd /opt
git clone https://github.com/librenms/librenms.git
```

### MariaDB Database Configuration

On the database side, a few SQL commands to prepare everything:

```sql
CREATE DATABASE librenms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'librenms'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON librenms.* TO 'librenms'@'localhost';
FLUSH PRIVILEGES;
```

A small optimization added: `innodb_file_per_table=1` in `/etc/mysql/mariadb.conf.d/50-server.cnf` for better performance.

### Nginx Setup

For the web interface, we use the configuration provided by LibreNMS:

```bash
cp /opt/librenms/librenms.conf /etc/nginx/conf.d/librenms.conf
```

We modify the `server_name` to point to our server's IP (10.24.0.x), and remove the default site:

```bash
rm /etc/nginx/sites-enabled/default
```

Then service restart:

```bash
systemctl restart nginx
systemctl restart php8.3-fpm
```

### Permission Management

This is often where things get stuck. We need to set the correct rights on log and storage folders:

```bash
setfacl -d -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
setfacl -R -m g::rwx /opt/librenms/rrd /opt/librenms/logs /opt/librenms/bootstrap/cache/ /opt/librenms/storage/
chown -R librenms:librenms /opt/librenms
```

At this stage, the complete LEMP stack is operational. We can verify everything is in place: Ubuntu 24.04, Nginx active, PHP 8.3 functional. The foundation is ready for the next configuration steps.

<img width="1086" height="486" alt="Screenshot 2025-12-25 143211" src="https://github.com/user-attachments/assets/e5d50b9b-97b2-42d3-885f-08d6c92bd69e" />

### Web interface configuration and debugging issues

After installing everything on the server side, normally you go through the web interface (`http://10.24.0.x/install`) to finalize. In theory, it's simple. In practice...

#### First crash: The time zone war

As soon as we try to connect to the database, the installer blocks us with a clear error: **"Time between this server and the mysql database is off"**.

<img width="479" height="700" alt="Screenshot 2025-12-24 215819" src="https://github.com/user-attachments/assets/5e0cc5af-0d5d-436a-bf57-57697c9977b0" />

> Blocking error due to time synchronization between PHP and MySQL.

The problem? PHP and MySQL are not on the same time. For LibreNMS, which manages real-time logs and alerts, this is a deal-breaker.

**Solution:** Force the time zone to Europe/Brussels for the entire system:

```bash
sudo timedatectl set-timezone Europe/Brussels
```

<img width="575" height="38" alt="Screenshot 2025-12-24 220022" src="https://github.com/user-attachments/assets/05deedb7-2408-444f-a664-598c70983db9" />

> System time zone correction to Europe/Brussels.

After a restart, the error disappears.

#### Second hurdle: The phantom .env file

**Next step:** Create the admin user. It crashes again, with `Access denied for user 'librenms'@'localhost'`. Worse, when trying to run the script manually, `adduser.php: command not found`.

<img width="696" height="388" alt="Screenshot 2025-12-24 222001" src="https://github.com/user-attachments/assets/544064f1-63d0-4314-8752-4fcac9e9c7ba" />

> Database connection failure due to missing environment file.

We dig a bit. The issue comes from a file that should exist but doesn't: **`.env`**. Without it, LibreNMS tries to connect to the database without a password, which obviously fails.

* **Correction:** Create this file from the provided template:

```bash
cd /opt/librenms
sudo cp .env.example .env
sudo chown librenms:librenms .env
```

<img width="509" height="43" alt="Screenshot 2025-12-24 222317" src="https://github.com/user-attachments/assets/855b3a15-160b-436c-80e3-5c261bd06322" />

> Manual generation of the .env file to define database access.

#### Finally, it works

With the `.env` file in place, the web installer can finally write to it. The connection to MariaDB succeeds, and the admin creation screen appears without errors.
We create the `admin` account, and there we go: we access the main dashboard.

These two problems (time zone and missing .env file) are common in LibreNMS installations. Solving them manually is part of the process when you want to truly understand how the tool works under the hood.

<img width="722" height="764" alt="Screenshot 2025-12-24 221212" src="https://github.com/user-attachments/assets/9e07cc49-7c22-4efc-b751-44c1f91e069e" />

> Connection success: Access to the administrator account creation.

## 2. Starting the polling engine and debugging

Once the web interface is operational, the real work begins: activating the "poller". This is what will regularly query all devices via SNMP to collect data and feed the graphs.

### First technical choice: Cron or Systemd?

LibreNMS offers two methods to manage polling:

1. **The Dispatcher Service (Systemd):** Modern method, the process stays in memory
2. **Classic Cron:** The proven method, which runs the script every minute

We first tested with the Dispatcher service. Problem: the service was active, but no data arrived in the RRD files. The graphs remained empty.

<img width="706" height="242" alt="Screenshot 2025-12-25 013652" src="https://github.com/user-attachments/assets/dd2f0a3e-8f6d-44d4-989b-59901c489a0e" />

> Failure to start the LibreNMS Scheduler service via Systemd.

**Decision made:** We switch to **Cron**. It's easier to debug in our environment. We'll use the **Python wrapper** (`poller-wrapper.py`) which is more performant thanks to multi-threading than the old PHP wrapper.

### Setting up the Cron file

The file `/etc/cron.d/librenms` did not exist by default. We create it manually with this configuration:

* Discovery of new devices every 6 hours
* Polling every 5 minutes with 16 threads
* Daily maintenance tasks

**Command to generate the file:**

```bash
sudo bash -c 'cat << EOF > /etc/cron.d/librenms
33   */6  * * * librenms    /opt/librenms/cronic /opt/librenms/discovery-wrapper.py 1
*/5  * * * * librenms    /opt/librenms/discovery.php -h new >> /dev/null 2>&1
*/5  * * * * librenms    /opt/librenms/cronic /opt/librenms/poller-wrapper.py 16
15   0    * * * librenms    /opt/librenms/daily.sh >> /dev/null 2>&1
* * * * * librenms    /opt/librenms/alerts.php >> /dev/null 2>&1
*/5  * * * * librenms    /opt/librenms/poll-billing.php >> /dev/null 2>&1
01   * * * * librenms    /opt/librenms/billing-calculate.php >> /dev/null 2>&1
*/5  * * * * librenms    /opt/librenms/check-services.php >> /dev/null 2>&1
EOF'
```

### The unexpected crash: The missing config file

With Cron activated, a new error appears in the logs: `Array to string conversion`. The poller cannot communicate with devices, it misinterprets the SNMP community "public".

We dig and discover the problem: the main configuration file `/opt/librenms/config.php`... does not exist! LibreNMS was running on an unstable ghost configuration.

<img width="704" height="201" alt="Screenshot 2025-12-25 015723" src="https://github.com/user-attachments/assets/4a36791a-eee6-4e74-b58a-e89a432cd536" />

> Evidence of the absence of the config.php file (only .default is present).

**Solution:** Recreate the file from the official template:

```bash
cp /opt/librenms/config.php.default /opt/librenms/config.php
```

Then edit to correct the SNMP community format. In the file, we make sure to have:
```php
$config['snmp']['community'] = array("public");
```

<img width="716" height="764" alt="Screenshot 2025-12-25 015833" src="https://github.com/user-attachments/assets/4e9580b6-3a99-497d-91d2-1b95b917045d" />

> Manual restoration and correction of the configuration file.

### Final adjustment: Permissions

After all these manual manipulations (and the associated `sudo` commands), some files have changed owners. We need to restore the rights so the `librenms` user can write graphs:

```bash
chown -R librenms:librenms /opt/librenms
chmod -R 775 /opt/librenms/rrd /opt/librenms/logs
```

### Final validation

A manual test of the wrapper confirms everything works: the 5 devices (localhost, Windows Server, pfSense, and the two Proxmox nodes) are queried in less than 4 seconds.

<img width="1090" height="194" alt="Screenshot 2025-12-25 122434" src="https://github.com/user-attachments/assets/ee41025b-203d-4ca3-a382-5e814e623acc" />

> Success of the manual polling test on the entire infrastructure.

Result: the validation tool (`validate.php`) passes all checks, and the first network traffic graphs appear in the dashboard. Monitoring is finally active.

`
sudo -u librenms /opt/librenms/validate.php 
`

<img width="842" height="736" alt="image" src="https://github.com/user-attachments/assets/d162d599-6e92-401b-b69b-35af1ded6a42" />

> The troubleshooting tool passes all tests; there are no errors.

---

Perfect! These screenshots are exactly what's needed for the "Configuration" part. They prove that you not only added the device but also secured the configuration (by restricting IPs on Windows, for example).

Here is the **Complete and Final Part 3**, with your new images inserted in the right places and adapted captions.

---

## 3. Integrating devices into monitoring

The LibreNMS server is ready, but the most interesting part remains: configuring the devices to accept monitoring requests. Each system has its own method, sometimes simple, sometimes a bit technical.

### The Proxmox hypervisors

Proxmox runs on Debian, so the approach is classic. We install the `snmpd` package via `apt`, but the default configuration only listens on localhost. We need to modify `/etc/snmp/snmpd.conf` to listen on all interfaces (`udp:161`) with the community `public`. After a service restart, we can add the host to LibreNMS via its IP address.

### The pfSense firewall

On pfSense, it's simpler: everything is done through the web interface. In **Services > SNMP**, we enable the service, define port 161 and the community `public`.

<img width="1097" height="695" alt="Screenshot 2025-12-24 234009" src="https://github.com/user-attachments/assets/cd809789-3e1b-4853-aff6-d822583083a7" />

> Activation of the SNMP daemon and community definition on pfSense.

The interesting part is that we can precisely select which modules to activate:
- MibII for basic network information
- Host Resources for CPU and memory
- PF for firewall statistics
- Netgraph for connections

<img width="1081" height="539" alt="Screenshot 2025-12-24 234139" src="https://github.com/user-attachments/assets/6d2a46c4-fa0d-4070-aefb-d268e338c110" />

> Selection of SNMP modules and binding to network interfaces.

We also bind the service to the LAN interface only, since our LibreNMS server is on this network.

Once validated, LibreNMS immediately starts pulling traffic, CPU load, and memory usage from the firewall.

<img width="890" height="427" alt="Screenshot 2025-12-25 005640" src="https://github.com/user-attachments/assets/da5b90a9-c343-4f26-80f1-c1230a6e7498" />

> pfSense dashboard in LibreNMS: Network traffic and system load.

### The Windows Server 2025

Windows is always a special case. SNMP is not installed by default - it's a "Feature" that must be added via Server Manager.

<img width="1019" height="776" alt="Screenshot 2025-12-24 232524" src="https://github.com/user-attachments/assets/aa735258-47dd-45ae-92f4-75a0e8c9f0fd" />

> Adding the SNMP Service feature via Server Manager.

Once installed, configuration is done in `services.msc`. In the properties of the **SNMP Service**, under the **Security** tab, we do two important things:

1. Add the `public` community as **READ ONLY** (obviously not write)
2. Restrict access: only the IP of the LibreNMS server (`10.24.0.98`) and localhost

<img width="1169" height="605" alt="Screenshot 2025-12-24 233006" src="https://github.com/user-attachments/assets/56333a73-2391-481a-a3d2-0bcab26a0f99" />

> Community configuration and IP-based access restriction (Allow List).

This last step is crucial for security. It prevents anyone on the network from querying the Windows server.

After restarting the service (via PowerShell: `Restart-Service SNMP`), the server appears online in LibreNMS. We finally get complete monitoring: CPU, memory, network traffic, everything is there.

<img width="911" height="399" alt="Screenshot 2025-12-25 120432" src="https://github.com/user-attachments/assets/8d9aa545-458c-4854-97eb-8872895bec63" />

> Active monitoring of Windows Server 2025 (CPU, Memory, Traffic).

Each type of device was thus integrated with its own method, but the result is the same: a centralized view of the entire infrastructure's status.

<img width="1382" height="620" alt="Screenshot 2025-12-25 160329" src="https://github.com/user-attachments/assets/836b4fdd-b57d-4685-8386-11b35a33df37" />

> All devices have been added according to the methods listed earlier; they are now visible in this list which groups all servers in the infrastructure.

<img width="1398" height="773" alt="Screenshot 2025-12-25 141600" src="https://github.com/user-attachments/assets/dd5c3266-bc42-4996-b2fb-5d7c6aa3e366" />

> Operational dashboard displaying real-time network traffic.

# 2 Synthesis on SNMP-related concepts

## MIB and OID

### a. OID (Object Identifier): The GPS address

An OID is a sequence of numbers separated by dots (e.g., `1.3.6.1.4.1...`).

* **Analogy to understand:** Imagine a library. Each book has a unique call number. The OID is this call number.
* **Structure:** It's a hierarchy (a tree).
* `1` (ISO)
* `.3` (Org)
* `.6` (DoD)
* `.1` (Internet)
* ... until reaching the leaf of the tree which is the precise data (e.g., "CPU Temperature").

* **In the Lab:** When LibreNMS queries pfSense, it doesn't send the question "What is your CPU load?". It sends "Give me the value of `.1.3.6.1.4.1.12325.1.1.2.1.1`".

### b. MIB (Management Information Base): The Dictionary

The MIB is a database or a text file.

* **Role:** It's the translator. Without a MIB, a human only sees incomprehensible sequences of numbers. The MIB says: "Note, the OID `1.3.6...` corresponds to the text 'Memory Usage'".

There are two types:

* **Standard vs Proprietary:**
* *Standard (RFC1213):* Everyone has them (e.g., Network traffic, Uptime). That's why our Windows and Linux servers both display network traffic without special configuration.
* *Proprietary (Vendor specific):* Cisco, HP, or Microsoft create their own branches in the tree for their unique features.

* **In the Lab:** LibreNMS contains thousands of MIB files. When we added "Windows Server", LibreNMS loaded Microsoft's MIBs to know how to read Windows-specific data.

### c. SNMP (The Carrier)

This is the protocol that transports this information.

* **Get:** The server requests specific information (LibreNMS asks pfSense).
* **Walk:** The server requests "Give me everything you have in this branch of the tree" (this happens during discovery).
* **Trap:** The device shouts "Alert!" without being asked (Push).

## Community and Authentication

### What is an SNMP "Community String"?

The Community String is a **"Shared Password"** or a **"User Identifier"**.

**1. The Basic Concept**
When LibreNMS (the Manager) sends a question to your pfSense (the Agent) like *"How much traffic is passing through the WAN port?"*, it must prove it has the right to ask.
It therefore includes this password (the Community String) in its request.

* If pfSense sees that the password is correct (e.g., "public"), it responds.
* If the password is wrong, it silently ignores the request.

**2. Access Types (RO vs RW)**
We distinguish two types of rights associated with this string:

* **Read-Only (RO):** This is what we used. It allows *reading* statistics (CPU, RAM, Traffic) but not modifying the device configuration. This is the standard for monitoring.
* **Read-Write (RW):** This would allow LibreNMS to *modify* the router's configuration (e.g., shut down an interface). This is very dangerous and rarely used in modern security.

**3. The "Public" Problem**
"public" is the default string on almost all devices worldwide. It's the equivalent of leaving the password "admin" or "1234".
That's why on Windows, we configured security to only accept the IP of the LibreNMS server. Since the "public" password is known to everyone, anyone else on the network could have queried our server.

**4. The Security Flaw (Clear Text)**

The Community String travels **in plain text** on the network.
If a hacker runs a tool like Wireshark on the network, they can see "public" passing in the packets and use it to map the entire network. This is why SNMPv3 was invented (to encrypt this information).

## The Benefits of SNMPv3

In this laboratory, we deliberately used version **SNMPv2c**. Although this version brought major performance improvements compared to v1 (notably thanks to the `GetBulkRequest` command which allows retrieving large volumes of data in a single transaction), it retains a critical security flaw inherent to its design.

**1. The Limits of Version 2c (Used in the Lab)**
The security of SNMPv2c relies exclusively on the "Community String" (e.g., `public`). As observed during the theoretical analysis, this string acts as a password that travels **in plain text** on the network.
This vulnerability exposes the infrastructure to two major risks:

* **Sniffing:** An attacker can read monitoring data and map the network.
* **Spoofing:** Once the community is intercepted, an attacker can query devices on our behalf, or even modify their configuration if the community is in read-write mode.

**2. The Benefits Introduced by SNMPv3**
To meet the security requirements of modern networks, SNMPv3 introduces the User-based Security Model (USM). Its benefits are based on three pillars (often summarized by the security level `AuthPriv`):

* **Authentication:**
Unlike the shared community of v2c, v3 verifies the sender's identity via a Username/Password pair. Hashing algorithms (MD5 or SHA) ensure the password never travels in plain text.
* **Confidentiality (Privacy/Encryption):**
This is the major contribution of v3. The content of packets (Payload) is encrypted using robust algorithms (DES, 3DES or AES). Even if traffic is captured, the data remains unintelligible to a third party.
* **Integrity and Anti-Replay (EngineID):**
The protocol guarantees that the message was not altered during transit and uses mechanisms (EngineID and Timestamps) to prevent an attacker from capturing a valid packet to resend it later and fool the system.

While SNMPv2c remains relevant for isolated and secure local networks (LAN) due to its simplicity of implementation and low CPU consumption, **SNMPv3** is imperative as soon as monitoring crosses unsafe networks (WAN, Internet) or for environments requiring strict security compliance (Zero Trust).

## SNMP Traps

In our LibreNMS configuration, we set up a **Polling** mechanism: the server queries agents at regular intervals (every 5 minutes via Cron) to retrieve metrics. Although robust, this method introduces latency: a failure occurring between two polling cycles will only be detected at the next cycle.

This is where **SNMP Traps** come in.

**1. Definition and Operation**
Unlike Polling where the initiative comes from the server ("Pull" mode), a Trap is an unsolicited message sent by the agent to the server ("Push" mode).
When a specific event occurs on the device (e.g., fiber optic link failure, CPU overheating, unexpected reboot), the agent immediately generates an SNMP packet to the monitoring server (usually on UDP port 162).

**2. Advantages and Disadvantages**

* **Immediacy:** This is the major benefit. The administrator is alerted the second the incident occurs, without waiting for the next 5-minute scan.
* **Reliability (UDP):** Since Traps are sent via UDP, the agent has no guarantee that the server actually received the message. If the network is saturated at the time of the failure, the alert can be lost ("Fire and Forget").

**3. Application in the Laboratory**
During the configuration of the SNMP service on the **pfSense** firewall, we noted the presence of the *"Enable SNMP Traps"* option. Activating this option would have allowed the firewall to proactively send security alerts (intrusion attempts) or status alerts (interface failover) to LibreNMS, thus complementing the traffic graphs obtained by polling.

---

## Bibliography:

These links constitute the sources used to understand the requested and/or used concepts during this Lab 5.

- [SNMP installation](https://docs.librenms.org/Installation/Install-LibreNMS/)
- [SNMP configuration](https://docs.librenms.org/Support/SNMP-Configuration-Examples/)
- [SNMP concept](https://www.paessler.com/it-explained/snmp)
- [OID and MIB](https://www.paessler.com/it-explained/snmp-mibs-and-oids-an-overview)
- [Community and authentication](https://www.paessler.com/fr/it-explained/what-is-an-snmp-community-string)
- [The advantages of SNMPv3](https://www.auvik.com/franklyit/blog/difference-between-snmp-v2-v3/)
- [SNMP Trap](https://www.solarwinds.com/resources/it-glossary/snmp-traps)

---

### AI Usage Statement

For the realization of this Lab, the use of AI was solicited. It is easy to follow the documentation instructions: just read, copy the commands, paste them into the terminal, and wait... And then it doesn't work as expected. Luckily, LibreNMS provides troubleshooting commands to find out where the problem is, and it's easy afterwards to check what's missing. However, it's more complicated when you need to read logs, having to read hundreds of lines and find where **Fail** is written, it's a bit annoying...

- So I use AI in those cases. Copy-paste the logs into an AI and ask it to find the error, read it, and ask what to do (which is often written right below the error).

- AI was also used for the spell-checking of this wiki. We know how to write, but the AI solution for correction is much faster. What I could have also done is write in Word, which has an integrated spell checker, but... it would have taken me extra time...

- To understand certain concepts, I also asked it to simplify the explanations, often used at the beginning of the lab. We only truly understand by making mistakes, drilling, and practicing.

---

## Group Members:

   - DIALLO Alhssanesanée (Hassan-Mumu)
   - ARENS Benjamin (Toruke)
   - MAYALA-LUNEKO Loyde (Loyde07)
   - BOUZIANI Rajae (RajaeBou)
