# **Lab 2 Documentation - Group 27**

Before we detail the procedures, let's update our infrastructure's description to show the important changes from this lab.

## Infrastructure

### **1. Introduction and Objective**

This document describes the current state of our lab infrastructure. The project's objective is to build a complete, segmented, and manageable server infrastructure, starting from the basic network components and moving towards deploying application services.

At this stage, our infrastructure has evolved from a single, isolated hypervisor to a **two-node Proxmox cluster (`hyps2701` and `hyps2702`)**. We have also set up the foundations for a **storage area network (SAN)** and a migration network, which allows for high availability and load balancing for our virtual machines.

### **2. Network Diagram**

![lab02](https://github.com/user-attachments/assets/bb86b08e-b966-4efa-ae26-8f0c65205450)

### **3. IP Addressing Plan**

The addressing plan has been expanded to include our second hypervisor and the specialised networks.

| Network (Logical Name) | Description | Network Address / CIDR | Notable Static Addresses |
| :--- | :--- | :--- | :--- |
| **Management (`stuMgm`)** | Network for managing our equipment. | `172.31.80.0/24` | `172.31.80.27` (hyps2701) <br> `172.31.80.127` (hyps2702) <br> `172.31.80.227` (pfSense) |
| **Storage (`stuSan`)** | Dedicated network for iSCSI storage traffic. | `10.250.0.0/24` | `10.250.0.27` (hyps2701) <br> `10.250.0.127` (hyps2702) |
| **Migration (`stuMig`)** | Dedicated network for VM migration. | `10.250.1.0/24` | `10.250.1.27` (hyps2701) <br> `10.250.1.127` (hyps2702) |
| **VMs - VLAN 270 (`LAN_VMs`)** | Main network for our virtual machines. | `10.27.0.0/24` | `10.27.0.254` (pfSense Gateway) |
| **WAN (`stuWan`)** | Network segment for external access. | `172.31.90.0/24` | `172.31.90.27` (pfSense WAN Interface) |

### **4. Description of Active Components**

**The Hypervisors: `hyps2701` and `hyps2702` are now in a cluster**

* **System**: Proxmox Virtual Environment
* **Cluster**: The two nodes form the `cluster-27`, allowing for central management and VM migration.
* **Network Configuration** (identical on both, except for IPs):
  * **Management Interface (`vmbr0`)**: `172.31.80.27` for `hyps2701` and `172.31.80.127` for `hyps2702`.
  * **VMs Bridge (`vmNet`)**: A "VLAN aware" bridge for VM traffic.
  * **SAN Bridge (`san`)**: A dedicated storage bridge with an **MTU of 9000**.
  * **Migration Bridge (`mig`)**: A dedicated bridge for VM migration.
* **Storage Configuration**:
  * **Local ZFS Storage (`zfs-data`)**: Each node keeps its own redundant local storage.
  * **Shared Storage (`lvm-san-27`)**: A new **shared LVM** storage is now available on both nodes. It is based on an iSCSI target and is designed to host the disks of VMs that require high availability.

---

## **Lab 2 Procedures**

### **Part 3: Setting up the Proxmox Cluster and SAN**

The goal of this part is to evolve our infrastructure from a single hypervisor to a two-node cluster with shared storage, which is the foundation for high availability.

#### **A. Prerequisite: Deploying the Second Hypervisor (`hyps2702`)**

1. **Proxmox Installation**: We deployed a second Proxmox server (`hyps2702`) following the same procedure as the first one (from Lab 1).
    * **Important**: The only major difference during the installation was the network addressing:
        * **Hostname (FQDN)**: `hyps2702.lab.ephec-ti.be`
        * **IP Address**: `172.31.80.127/24` (we added 100 to the last octet of the first hypervisor's IP).
        * **Gateway** and **DNS Server** remained `172.31.80.254`.

<img alt="Screenshot of 2025-10-30 16-38-12" src="https://github.com/user-attachments/assets/c425ad65-0958-4817-b790-c7f579e6904a" />

<img alt="Screenshot of 2025-10-30 16-38-22" src="https://github.com/user-attachments/assets/cc71e1b3-e9d6-4c75-9627-5436fe6713c2" />

2. **Creating a Second VM**: For our validation tests, we created a second Debian virtual machine (`deb02`) on our first hypervisor.

#### **B. Preparing the Networks on Both Hypervisors**

Before creating the cluster, we needed to prepare the specialised networks on **each of our two hypervisors** (`hyps2701` and `hyps2702`).

1. **Interface Table**: To avoid mistakes, we first listed the interfaces for each server.

    | Hypervisor | Linux Name | MAC Address | Logical Network (Parent Bridge) | Associated Proxmox Bridge |
    | :--- | :--- | :--- | :--- | :--- |
    | **`hyps2701`** | `ens18` | `BC:24:11:44:BC:D7` | `stuMgm` | `vmbr0` |
    | **`hyps2701`** | `ens19` | `BC:24:11:03:B0:52` | `stuVmNet` | `vmNet` |
    | **`hyps2701`** | `ens20` | `BC:24:11:25:78:B8` | `stuMig` | `mig` |
    | **`hyps2701`** | `ens21` | `BC:24:11:54:C3:01` | `stuSan` | `san` |
    | **`hyps2702`** | `ens18` | `BC:24:11:1F:A2:B3` | `stuMgm` | `vmbr0` |
    | **`hyps2702`** | `ens19` | `BC:24:11:76:84:C8` | `stuVmNet` | `vmNet` |
    | **`hyps2702`** | `ens20` | `BC:24:11:B8:AA:F3` | `stuMig` | `mig` |
    | **`hyps2702`** | `ens21` | `BC:24:11:0B:71:05` | `stuSan` | `san` |

2. **Creating Linux Bridges**: In the web interface of each Proxmox node (`System > Network`), we created the following bridges:
    * **`san` Bridge**:
        * **IP/CIDR**: `10.250.0.27/24` (on hyps2701) and `10.250.0.127/24` (on hyps2702).
        * **Bridge ports**: The physical interface connected to the `stuSan` network.
        * **MTU**: **`9000`** (Very important to optimise iSCSI storage traffic).
    * **`mig` Bridge**:
        * **IP/CIDR**: `10.250.1.27/24` (on hyps2701) and `10.250.1.127/24` (on hyps2702).
        * **Bridge ports**: The physical interface connected to the `stuMig` network.
    * **`vmNet` Bridge**: We checked that this bridge, created in lab 1, existed on both nodes, without an IP and with the "VLAN aware" option ticked.

<img alt="Screenshot of 2025-10-30 17-12-39" src="https://github.com/user-attachments/assets/56ab9306-1515-49be-a214-b863cd8218d5" />

<img alt="Screenshot of 2025-10-30 17-14-51" src="https://github.com/user-attachments/assets/5d1cd818-09f7-4f90-87a0-973b839f6b24" />

3. **Apply**: After each network configuration, we clicked **`Apply Configuration`**.

#### **C. Creating the Proxmox Cluster**

1. **Create the Cluster (on `hyps2701`)**:
    * We connected to `hyps2701`.
    * In `Datacenter > Cluster`, we clicked `Create Cluster`.
    * **Cluster Name**: `cluster-27`.
    * **Cluster Network**: We selected the migration network (`10.250.1.27/24`).

<img alt="Screenshot of 2025-10-30 17-16-06" src="https://github.com/user-attachments/assets/96eb763a-4323-4d84-b725-942f62a9a203" />

<img alt="Screenshot of 2025-10-30 17-16-37" src="https://github.com/user-attachments/assets/540a81c8-0de4-41ed-9d99-2e50840d4508" />

2. **Joining the Cluster (from `hyps2702`)**:
    * On `hyps2701`, we went to `Datacenter > Cluster` and clicked on `Join Information` to copy the connection info.
    * Then, we connected to `hyps2702`.
    * In `Datacenter > Cluster`, we clicked `Join Cluster`, pasted the information, and entered the root password for `hyps2701`.

<img alt="Screenshot of 2025-10-30 17-17-18" src="https://github.com/user-attachments/assets/528a27b7-1410-4e54-a97a-c1c2df3b773c" />

<img alt="Screenshot of 2025-10-30 17-18-04" src="https://github.com/user-attachments/assets/53139409-19c3-4575-a89a-63e468f3041c" />

<img alt="Screenshot of 2025-10-30 17-19-26" src="https://github.com/user-attachments/assets/5066f9d6-9c10-486e-9c24-b7c3d935dcce" />

After a few moments, both servers appeared under the same `Datacenter` in the web interface, which confirmed the operation was successful.

<img alt="Screenshot of 2025-10-30 17-23-40" src="https://github.com/user-attachments/assets/5922f129-9d4b-4577-b963-33dc71ee593d" />

#### **D. Configuring the Shared Storage (SAN)**

1. **Adding the iSCSI Target**:
    * In `Datacenter > Storage`, we clicked `Add > iSCSI`.
    * **ID**: `san-iscsi-27`.
    * **Portal**: `10.250.0.201` (the IP of the iSCSI storage server, which depends on the physical hypervisor our VMs are running on).
    * **Target**: The tool scanned and we selected the target corresponding to our group 27.

<img alt="Screenshot of 2025-10-30 17-30-45" src="https://github.com/user-attachments/assets/5c01fc97-8433-4467-a118-7b76007f68d0" />

2. **Creating the Shared LVM Volume**:
    * In `Datacenter > Storage`, we clicked `Add > LVM`.
    * **ID**: `lvm-san-27`.
    * **Base storage**: We selected the iSCSI storage we had just added (`san-iscsi-27`).
    * **Volume Group**: We selected the volume corresponding to our group.
    * **Shared**: **We ticked this crucial box** so that the storage would be accessible by both nodes.

<img alt="Screenshot of 2025-10-30 17-32-39" src="https://github.com/user-attachments/assets/f5a81f3b-df13-467f-995f-60d429795e31" />

#### **E. Validation**

The configuration is finished, so now it's time to test it.

1. **Migrating a VM**:
    * On `hyps2701`, we right-clicked on our `deb02` VM and chose `Migrate`.
    * **Target node**: `hyps2702`.
    * **Target storage**: **`lvm-san-27`**.
    * The offline migration (the VM was turned off) moved the VM and its disk to the new node and the new storage.

<img alt="image" src="https://github.com/user-attachments/assets/f7f5b8dc-57ee-4f06-8c62-4a92d0ed233f" />

<img alt="image" src="https://github.com/user-attachments/assets/7504b929-7031-4661-a54e-1883236f58d4" />

<img alt="image" src="https://github.com/user-attachments/assets/e608c371-1bfe-4b21-84e9-1ee2f3ac58df" />

2. **Connectivity Test**:
    * We started our two VMs (`deb01` on `hyps2701` and `deb02` on `hyps2702`).
    * We checked that they both received an IP address from our pfSense.
    * From the console of `deb01`, we pinged the IP of `deb02`. The ping worked, which confirmed that network communication is maintained even when the VMs are on different hypervisors.

<img alt="image" src="https://github.com/user-attachments/assets/920ec95f-8654-4439-a0e8-2ede62634851" />

<img alt="image" src="https://github.com/user-attachments/assets/073c9631-2323-4a22-968e-1c86f20f0619" />

Our cluster is now fully functional, with shared storage that allows for the migration of virtual machines.
