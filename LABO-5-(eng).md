# **Lab 5 Documentation - Group 27**

## **Infrastructure**

### **1. Introduction and Objective**

This document describes the implementation of monitoring for our virtualisation infrastructure. After deploying our Proxmox cluster, the objective is now to monitor it.

At this stage, our infrastructure has been enhanced with a **monitoring server (`nmss2701`)** hosting the **LibreNMS** application via Docker. This server's role is to actively supervise the health and performance of our two Proxmox hypervisors (`hyps2701` and `hyps2702`) using the SNMP protocol.

### **2. Network Diagram**

![labo_05](https://github.com/user-attachments/assets/26b7cc6c-2f5a-49e7-a667-eeb2e7409957)

### **3. IP Addressing Plan**

| Network (Logical Name) | Description | Network Address / CIDR | Notable Static Addresses |
| :--- | :--- | :--- | :--- |
| **VM Network (VLAN 270)** | Main network for our virtual machines. | `10.27.0.0/24` | `10.27.0.254` (pfSense Gateway) <br> **`10.27.0.250` (LibreNMS Server)** |
| *... (the rest of the table remains unchanged) ...* | | | |

---

## **Lab 5 Procedures**

### **Part 4: Deploying the LibreNMS Monitoring Server**

The objective of this part is to install and configure the LibreNMS application using Docker to supervise our Proxmox cluster.

#### **A. Preparing the Docker Host Server (`nmss2701`)**

1. **VM Creation**: We created a new Debian 12 VM named `nmss2701` on our cluster.
    * **Network**: Connected to the `vmNet` bridge with **VLAN Tag 270**.
    * **Static IP**: We assigned it the static IP `10.27.0.250/24` directly in its network configuration.
    * **Gateway**: `10.27.0.254`.
2. **Prerequisite Installation**: We updated the system and installed the necessary packages for Docker.

*Screenshot of the VM configuration and connectivity test.*
<img alt="installation_lnms_01" src="https://github.com/user-attachments/assets/d109d236-3946-4d42-a1bb-2fa2fa32a72b" />
<img alt="installation_lnms_02" src="https://github.com/user-attachments/assets/152b4388-a781-4f3e-a882-927cc4d90c53" />

#### **B. Installing the Docker Environment**

The following commands were executed on `nmss2701` to install Docker Engine and Docker Compose.

```bash
# 1. Update the system and install dependencies
sudo apt update && sudo apt upgrade -y
sudo apt install -y ca-certificates curl gnupg

# 2. Add Docker's official GPG key and repository
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 3. Install Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 4. Add the current user to the 'docker' group (requires logging out and back in)
sudo usermod -aG docker $USER
```

#### **C. Deploying and Validating LibreNMS**

1. **Preparing the configuration files**:

    ```bash
    # Clone the official project and navigate to the correct folder
    git clone https://github.com/librenms/docker.git
    cd docker/examples/compose/

    # Create the .env file and edit it
    cp compose.env .env
    nano .env
    ```

    *Minimal configuration set in `.env`*:

    ```ini
    TZ=Europe/Brussels
    MYSQL_PASSWORD=YourStrongPassword
    DB_PASSWORD=YourStrongPassword
    LNMS_PASS=YourAdminPassword
    SNMP_COMMUNITY=public
    ```

2. **Launching the application**:

    ```bash
    docker compose up -d
    ```

3. **Finalising the installation** (after waiting 1-2 minutes):

    ```bash
    # Create the database schema
    docker compose exec --user librenms librenms php /opt/librenms/lnms migrate --force

    # Validate the installation
    docker compose exec --user librenms librenms php validate.php
    ```

### **Part 5: Configuring the Proxmox Hosts for Monitoring**

#### **A. Updating Proxmox Repositories**

To be able to install packages, we first had to configure our two hypervisors (`hyps2701` and `hyps2702`) to use the free public repositories.

1. **Disabling "Enterprise" Repositories**: We commented out the contents of the `/etc/apt/sources.list.d/pve-enterprise.sources` and `/etc/apt/sources.list.d/ceph.sources` files.
2. **Adding "No-Subscription" Repositories**: We created new configuration files pointing to `http://download.proxmox.com` with the `pve-no-subscription` and `no-subscription` components.
3. **Full System Upgrade**: We then updated and upgraded both servers.

    ```bash
    apt clean
    apt update
    apt dist-upgrade -y
    apt autoremove -y
    reboot
    ```

#### **B. Installing and Configuring the SNMP Agent**

On each Proxmox hypervisor, we installed and configured the SNMP agent to respond to our LibreNMS server.

```bash
# 1. Install the service
apt install snmpd -y

# 2. Configure the service
nano /etc/snmp/snmpd.conf
```

*Contents of the `snmpd.conf` file*:

```conf
rocommunity public 10.27.0.250
sysLocation "EPHEC - Network Lab"
sysContact  c.vier@students.ephec.be```

```bash
# 3. Restart and check the service
systemctl restart snmpd
systemctl status snmpd
```

#### **C. Adding the Hypervisors in LibreNMS**

From the LibreNMS web interface (`http://10.27.0.250:8000`), we added our two hypervisors via the `Devices > Add Device` menu, specifying their management IPs (`172.31.80.27` and `172.31.80.127`) and the SNMP community `public`.

<img alt="image" src="https://github.com/user-attachments/assets/9cf9ea48-f492-4b85-8707-b6f16d7b45bb" />

---

## **Theoretical Synthesis on SNMP (Insight)**

This section aims to demonstrate our personal understanding of the fundamental concepts of the SNMP protocol.

### **1. OID and MIB: The Device's Dictionary**

The MIB (Management Information Base) is a virtual database that structures the management information of a network entity in a standardised way. It does not contain the actual values but rather the definition, type, description, and access level of the variables. A MIB has a tree-like hierarchy, starting from the ISO root down to the desired variable.

An OID (Object Identifier) is the unique address of a network entity's variable within the MIBs. It is a sequence of numbers separated by dots, for example: `1.3.6.1.2.1.1.5.0` → the device's hostname (sysName). There are standard OIDs (which are the same for all devices) and proprietary OIDs (which are specific to a manufacturer). An OID can represent a single object when it ends with `.0` (a "scalar" OID) or a table row (an "instance" OID), for example: `ifInOctets.5` = octets received on interface number 5 → full OID = `1.3.6.1.2.1.2.2.1.10.5`.

The monitoring server (LibreNMS) stores the MIBs it needs to translate OIDs into human-readable names. It sends requests for OIDs to the SNMP agent, which is responsible for storing and returning the variables' values.

### **2. Community and Authentication: The Security of SNMP**

In `SNMPv1`/`SNMPv2c`, there is no real authentication, meaning there is no user with a password. The only mechanism is the "Community string". It is a character string that is shared between the manager and the agent. The manager sends a request to an agent with its community string **in cleartext**. The agent receives it and checks if the community string is present in its configuration. If it recognizes it, it processes the request; otherwise, it ignores it.

### **3. Benefits of SNMPv3**

The first benefit of SNMPv3 is the implementation of unique users with a password system. This allows for proof of identity through a hashed password sent with the request. It also enables granular permissions.

The second benefit is data integrity. Each request is signed, which protects against "man-in-the-middle" attacks.

The third benefit is data encryption. All requests are encrypted and therefore unreadable by an attacker who manages to intercept them.

### **4. SNMP Traps: Active vs. Passive Monitoring**

An SNMP Trap is a concept of asynchronous communication initiated by the agent. The agent sends data to the manager based on events occurring on the network entity. This allows, for example, to be notified instantly when a network entity goes down or experiences a critical error.

### **5. Frame Analysis with Wireshark**

* **Capture 1: A `GetRequest` from LibreNMS to a Proxmox server.**

    *In this screenshot, we can see the LibreNMS manager (`10.27.0.250`) sending a `GetRequest` to `hyps2701` (`172.31.80.27`). It is requesting the value for OID `1.3.6.1.2.1.1.2.0`, which corresponds to `sysObjectID`. This OID represents the type and manufacturer of the SNMP software that the agent is using.*
    <img alt="capture 1" src="https://github.com/user-attachments/assets/2615de28-5128-481d-b930-6f5becab829b" />

    > [!NOTE]
    > We can see here that SNMPv2c is being used and that the community string is visible in cleartext, with the value 'public'.

* **Capture 2: The corresponding `GetResponse` from the Proxmox server to LibreNMS.**

    *In this screenshot, we see the response to the previous request. The hypervisor sends a `GetResponse` to the manager with another OID as the value: `1.3.6.1.4.1.8072.3.2.10`. This is translated to `linux OBJECT IDENTIFIER ::= { netSnmpAgentOIDs 10 }` and corresponds to a standard NET-SNMP agent for Linux.*
    <img alt="capture 2" src="https://github.com/user-attachments/assets/45cec148-4c40-4520-bb5c-8ed86e364676" />

---

### **Bibliography and References**

* <https://pve.proxmox.com/wiki/Package_Repositories>
