# **Lab 3 Documentation - Group 27**

**Authors:** Arno Stärkel and Clément Vier
**Date:** 14/11/2025

## Infrastructure

### **1. Introduction and Objective**

This document describes the status of our infrastructure for the third laboratory. After establishing high availability via a Proxmox cluster and shared storage (SAN), we now focus on the **service and directory** layer.

The goal is to deploy a complete **Microsoft Active Directory** environment on Windows Server 2025. This involves network segmentation changes (new VLANs) and reorganization of local storage to accommodate the large ISO images required for Windows installation.

### **2. Network Diagram**

![labo_03](https://github.com/user-attachments/assets/113771bf-b449-40a1-ade6-dcd16f80d396)

### **3. IP Addressing Plan**

The addressing plan has been extended to include subnets dedicated to Active Directory services and Windows clients, ensuring logical isolation.

| Network (Logical Name) | Description | Network Address / CIDR | Notable Static Addresses |
| :--- | :--- | :--- | :--- |
| **Management (`stuMgm`)** | Hypervisor administration. | `172.31.80.0/24` | `172.31.80.27` (hyps2701) <br> `172.31.80.127` (hyps2702) |
| **Storage (`stuSan`)** | iSCSI traffic. | `10.250.0.0/24` | `10.250.0.27` & `.127` |
| **Migration (`stuMig`)** | VM Migration (Cluster). | `10.250.1.0/24` | `10.250.1.27` & `.127` |
| **AD Servers (`VLAN 271`)** | **New:** Network dedicated to servers (DC). | `10.27.1.0/24` | `10.27.1.1` (dcss2701 - DC) <br> `10.27.1.254` (GW pfSense) |
| **AD Clients (`VLAN 272`)** | **New:** Network for client workstations. | `10.27.2.0/24` | `DHCP` (Dynamic range) <br> `10.27.2.254` (GW pfSense) |
| **WAN (`stuWan`)** | External access. | `172.31.90.0/24` | `172.31.90.27` (WAN pfSense) |

### **4. Description of Active Components**

**Proxmox Cluster: `cluster-27`**

* **Nodes**: `hyps2701` and `hyps2702`.
* **Network**: Unchanged bridge configuration (`vmbr0`, `vmNet`, `san`, `mig`), but the `vmNet` bridge now carries VLAN tags **271** and **272**.
* **Gateway**: **pfSense** virtual machine managing inter-VLAN routing and the firewall between Servers, Clients, and WAN zones.

**Storage Configuration (Lab 3 Update)**

* **Local Storage (Modified)**:
  * The previous local ZFS storage was removed to free up space.
  * A new **Directory** type storage was created on the hypervisors' local disk to store large ISO images (Windows Server 2025, VirtIO).
* **Shared Storage (`lvm-san-27`)**: Still active for VM disks, ensuring service continuity.

**New Virtual Machines (Windows)**

* **`dcss2701` (Domain Controller)**:
  * **OS**: Windows Server 2025.
  * **Role**: Domain Controller, DNS, DHCP.
  * **IP**: `10.27.1.1` (VLAN 271).
* **Client Workstation**:
  * **OS**: Windows Server 2025 (Workstation role).
  * **Role**: Client member of the `groupe-27.lab` domain.
  * **IP**: Dynamic (VLAN 272).

---

## Introduction

This document details the complete procedure for setting up an Active Directory infrastructure on Windows Server 2025. The objective is to deploy a domain controller, configure essential services (DNS, DHCP), manage Active Directory objects, and implement Group Policy Objects (GPOs) for centralized domain management.

## Prerequisites: Proxmox Environment Configuration

Before deploying the virtual machines, the Proxmox virtualization environment was prepared.

### 1. Storage Modification

To accommodate large ISO images, the storage space was reconfigured:

1. Deletion of the existing ZFS storage pool after verifying it was empty.
2. Wiping of the corresponding physical disks.
3. Creation of a new "Directory" type storage space at the Datacenter level, ensuring the "ISO image" content type is enabled.

<img alt="Directory creation on hypervisor" src="https://github.com/user-attachments/assets/6b7ae38e-3aec-4836-9929-c06f59bc73d2" width="49%"/> <img alt="Directory configuration on hypervisor" src="https://github.com/user-attachments/assets/88333371-46b8-40dc-b7f5-0b4a18fafde4" width="49%"/>
<img alt="Storage creation at Datacenter level" src="https://github.com/user-attachments/assets/8be9cb8b-590f-44f4-bbef-a1b779153890" width="49%"/> <img alt="Activating ISO content" src="https://github.com/user-attachments/assets/866246aa-db9d-4647-ae52-db03b4bec5da" width="49%"/>

### 2. VLAN Creation

Two distinct subnets were created to isolate the server and the client workstation:

* **VLAN 271**: For the server (10.27.1.0/24)
* **VLAN 272**: For the client (10.27.2.0/24)

These VLANs were configured on Proxmox and on the pfSense firewall, where the DHCP service was enabled for each interface, and a `pass any any` firewall rule was implemented to allow traffic during installation.

<img alt="Creating Linux VLAN 271 on Proxmox" src="https://github.com/user-attachments/assets/ed61172f-5d5f-4198-a2d3-e02103fe4f4a" width="49%"/> <img alt="Creating Linux VLAN 272 on Proxmox" src="https://github.com/user-attachments/assets/b63f1867-3029-4f00-ade4-19754524ac88" width="49%"/>
<img alt="Configuring VLAN interfaces on pfSense" src="https://github.com/user-attachments/assets/4c77bd0c-1d6c-4574-8bb8-5d1d6340ec75" width="49%"/> <img alt="Configuring DHCP service on pfSense" src="https://github.com/user-attachments/assets/cbf95e4a-9075-4941-baf5-ac865c62ef26" width="49%"/>

## Step 1: Domain Controller Deployment (dcss2701)

### 1. ISO Downloads

The two required ISO images were downloaded to the Proxmox storage:

* The **Windows Server 2025** installation ISO.
* The **VirtIO** drivers ISO (`virtio-win.iso`) for compatibility with virtualized hardware.

<img alt="Download Windows Server ISO" src="https://github.com/user-attachments/assets/bc10ad30-6c49-4578-87ef-f27478cd81f8" width="49%"/> <img alt="Download VirtIO ISO" src="https://github.com/user-attachments/assets/e6a31c24-b6ab-42b7-9ae8-3f68adb615e8" width="49%"/>

### 2. VM Creation and Installation

A virtual machine was created with the following specifications:

* **OS**: Windows Server 2025
* **Disk**: 50GB (SCSI, `virtio-scsi-single`)
* **CPU / Memory**: Sized as needed
* **Network**: VirtIO type, connected to VLAN 271

During installation, it was necessary to manually load the VirtIO drivers from the ISO for the installation disk to be recognized. Drivers for the network (`NetKVM`) and memory management (`Balloon`) were also installed.

<img alt="VM Creation - OS" src="https://github.com/user-attachments/assets/00bb6a42-3c88-4354-8877-c905d2f8fdd8" width="49%"/> <img alt="VM Creation - Disk" src="https://github.com/user-attachments/assets/f20a6438-1895-4cfd-b801-88cafe793778" width="49%"/>
<img alt="Loading VirtIO disk driver" src="https://github.com/user-attachments/assets/c3544804-2a1c-42d6-93d5-ad60bc6a7537" width="49%"/> <img alt="Windows installation finished" src="https://github.com/user-attachments/assets/c803b4b3-c207-41b7-938e-896b0c5f70c0" width="49%"/>

### 3. Initial Server Configuration

After installation, the following basic configurations were performed:

1. **Changing the computer name** to `dcss2701`.
2. **Time zone configuration** (Brussels, Amsterdam, etc.).
3. **Assignment of a static IP address**:
    * IP: `10.27.1.1`
    * Mask: `255.255.255.0`
    * Gateway: `10.27.1.254`
    * DNS: `10.27.1.254` (temporarily, will be changed later)
4. **System update** via Windows Update.
5. **Installation of missing drivers** via Device Manager using the VirtIO ISO.

<img alt="Configuring server name" src="https://github.com/user-attachments/assets/c270349a-76c4-48df-8282-43d70d63cb0a" width="49%"/> <img alt="Configuring static IP address" src="https://github.com/user-attachments/assets/6b993364-6515-4c0e-9dd9-25bf4a32e9e8" width="49%"/>

## Step 2: Promotion to Domain Controller

### 1. Role Installation

Via the "Server Manager", the following roles were added:

* **Active Directory Domain Services (AD DS)**
* **DNS Server**
* **DHCP Server**
* **File Server**

<img alt="Adding AD DS roles" src="https://github.com/user-attachments/assets/0a7e6399-4533-43b1-abf3-92d05c94d04a" width="49%"/> <img alt="Adding DNS, DHCP, File Server roles" src="https://github.com/user-attachments/assets/86a196e2-cc6d-4ba2-8eb2-59cc25788008" width="49%"/>

### 2. Server Promotion

Once the roles were installed, the server was promoted to a domain controller:

1. The **"Add a new forest"** option was selected.
2. The root domain name (FQDN) was set to **`groupe-27.lab`**.
3. The forest functional level was kept at **"Windows Server 2025"**.
4. A password for the Directory Services Restore Mode (DSRM) was defined.
5. Other options (NetBIOS, file paths) were left at default.

After installation and an automatic reboot, the server became the first domain controller of the new forest.

<img alt="DC Promotion - New forest" src="https://github.com/user-attachments/assets/6a9d24ac-a835-470c-939c-6737332dd049" width="49%"/> <img alt="Configuring domain name" src="https://github.com/user-attachments/assets/fced1678-288a-4e36-ab98-b7c5bbb7d3d3" width="49%"/>

### 3. Verification

The successful installation and operation of the domain controller were verified with the commands `dcdiag` and `dcdiag /test:DNS`, both of which returned a passed result.

## Step 3: Active Directory Management (ADUC)

The **"Active Directory Users and Computers" (ADUC)** console was used to organize the basic structure:

1. Creation of three **Organizational Units (OUs)** at the domain root:
    * `AD_users`
    * `AD_groups`
    * `AD_computers`
2. Creation of a **new user** ("Clément") in the `AD_users` OU.
3. Creation of a **new security group** ("students") in the `AD_groups` OU.
4. Addition of the user "Clément" as a **member of the "students" group**.

<img alt="Creating OUs" src="https://github.com/user-attachments/assets/78e19a70-7f6d-4093-be0b-81ae4f7d16f1" width="49%"/> <img alt="Creating user" src="https://github.com/user-attachments/assets/0ce34eaa-30a1-4a9d-b77e-f9936e1c6bda" width="49%"/>
<img alt="Creating group" src="https://github.com/user-attachments/assets/7731cfd3-b0cf-4494-a890-c2e1d99a6c9b" width="49%"/> <img alt="Adding user to group" src="https://github.com/user-attachments/assets/73b2d665-4a36-4940-a010-f491c9c783cc" width="49%"/>

## Step 4: Client Workstation Deployment and Joining

### 1. Creation and Configuration

A second Windows Server 2025 VM was created to serve as a client workstation, connected to **VLAN 272**. The installation and configuration of VirtIO drivers followed the same procedure as for the server.

### 2. Domain Join

To join the `groupe-27.lab` domain:

1. The client network configuration was modified to use the domain controller as the **primary DNS server** (`10.27.1.1`).
2. Via System Properties (`System Properties > Change...`), the machine was joined to the `groupe-27.lab` domain, providing the credentials of a domain administrator.
3. After a reboot, the client machine was part of the domain.

<img alt="Client DNS configuration" src="https://github.com/user-attachments/assets/dc3df06f-623d-4f27-b9d0-4dba9b9f08b1" width="49%"/> <img alt="Joining the domain" src="https://github.com/user-attachments/assets/c49da780-fad5-4d66-a9c3-b5d1b206a4d3" width="49%"/>

### 3. Verification

On the domain controller, the client computer object appeared in the "Computers" container. It was manually moved to the `AD_computers` OU. Finally, a successful connection to the client workstation was established using the domain account `groupe-27\Clément`.

<img alt="Moving computer object" src="https://github.com/user-attachments/assets/30320aba-c26b-429d-bdd7-a069aac14c63" width="49%"/> <img alt="Connecting with domain user" src="https://github.com/user-attachments/assets/a3989e5c-bc68-4175-b889-dd2abafac31b" width="49%"/>

## Step 5: Centralized Management with Group Policy (GPO)

A unified group policy was created to apply common configurations across the entire domain.

1. **GPO Creation**: In the "Group Policy Management" console, a new GPO named "Unified Domain Policy" was created and linked to the root of the `groupe-27.lab` domain.

    <img alt="Creating and linking GPO" src="https://github.com/user-attachments/assets/8709f7bd-c42d-4668-907d-b3c20b9ede32" width="49%"/> <img alt="GPO linked to domain" src="https://github.com/user-attachments/assets/67672380-0aee-4ff3-91fe-2545e79caf0f" width="49%"/>

2. **NTP Settings Configuration**: To ensure time synchronization throughout the domain.
    * Path: `Computer Configuration > Policies > Administrative Templates > System > Windows Time Service > Time Providers`
    * Setting: `Configure Windows NTP Client` enabled, with `pool.ntp.org,0x9` as the NTP server.

    <img alt="NTP Configuration" src="https://github.com/user-attachments/assets/cd501a57-1866-4908-bd4b-0b19c9c783b5" width="49%"/> <img alt="NTP client settings" src="https://github.com/user-attachments/assets/40eb632d-0a37-490c-b666-21d1262bbda5" width="49%"/>

3. **Password Complexity Policy Configuration**: To strengthen account security.
    * Path: `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy`
    * Settings: `Password must meet complexity requirements` enabled, and `Minimum password length` set to 10 characters.

    <img alt="Password complexity policy" src="https://github.com/user-attachments/assets/91f3d19b-e93a-4af7-94d4-529a11bab3cc" width="49%"/> <img alt="Minimum password length" src="https://github.com/user-attachments/assets/85922014-4367-4118-8dd8-b7187e899a88" width="49%"/>

4. **Allowing RDP connections for the "Students" group**: To allow members of this group to connect remotely.
    * **Log on right**:
        * Path: `Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment`
        * Setting: `Allow log on through Remote Desktop Services` configured to include the `students` group.
    * **RDP Activation and Firewall Rule**:
        * Path: `Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > ... > Connections` to enable RDP.
        * Path: `... > Security Settings > Windows Defender Firewall > ... > Inbound Rules` to allow RDP traffic (port 3389).

    <img alt="RDP Connection Authorization" src="https://github.com/user-attachments/assets/e448a097-f52e-41f4-96c2-c6ee1bfeac5b" width="49%"/> <img alt="Adding 'students' group" src="https://github.com/user-attachments/assets/13ff9067-978a-4bab-abdc-4f23c758be40" width="49%"/>
    <img alt="RDP Service Activation" src="https://github.com/user-attachments/assets/b499739b-01b7-4f87-91f5-4abed04a77c1" width="49%"/> <img alt="Firewall rule for RDP" src="https://github.com/user-attachments/assets/877beea0-9482-43c1-9eef-74712c004505" width="49%"/>

## Sources

* [Proxmox VE Wiki: Windows 2025 guest best practices](https://pve.proxmox.com/wiki/Windows_2025_guest_best_practices)