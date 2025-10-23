# **Lab 1 Documentation - Group 27**

**Authors**: Arno & Clément

**Date**: 23 October 2025

## **Infrastructure**

### **0. Diagram**

![labo1](https://github.com/user-attachments/assets/0794c907-c799-433c-a283-72a542a5a23b)

### **1. Introduction and Objective**

This document describes the current state of our laboratory infrastructure. The objective of this project is to build a complete, segmented, and manageable server infrastructure, starting from the basic network components through to the deployment of application services.

At this stage, we have established our network's foundation with a pfSense firewall and our first Proxmox hypervisor. The infrastructure is ready to host its first virtual machines.

### **2. Architecture and Network Diagram**

Our infrastructure is hosted within the EPHEC's virtualisation environment. Access is gained via a Jump Server, which provides us with a secure entry point into our management network.

The core of our network is our `fwns2701` firewall (pfSense), which routes traffic between our WAN (external access), our Management network (for administering equipment), and our VM networks.

Our `hyps2701` hypervisor (Proxmox) is connected to both the management network for its administration and a dedicated network for VMs.

**(We will insert a diagram here, created with a tool like `draw.io` or `Lucidchart`, to visualise the connections described below)**

### **3. IP Addressing Plan**

| Network (Logical Name) | Description | Network Address / CIDR | Default Gateway | Notable Static Addresses |
| :--- | :--- | :--- | :--- | :--- |
| **WAN (`stuWan`)** | Network segment for external access. | `172.31.90.0/24` | `172.31.90.254` | `172.31.90.27` (pfSense WAN Interface) |
| **Management (`stuMgm`)** | Administration network for our equipment. | `172.31.80.0/24` | `172.31.80.254` | `172.31.80.227` (pfSense MGM Interface) <br> `172.31.80.27` (Proxmox Management Interface) |
| **VMs - VLAN 270 (`LAN_VMs`)** | Primary network for our virtual machines. | `10.27.0.0/24` | `10.27.0.254` | `10.27.0.254` (pfSense VLAN Interface) <br> `10.27.0.253` (Test IP on Proxmox) |

### **4. Description of Active Components**

#### **a) Firewall / Router: `fwns2701`**

* **System**: pfSense Community Edition
* **Role**: It is the central router of our infrastructure. It handles firewall functions, acts as the default gateway for our internal networks, and serves as the DHCP server for the VM network.
* **Network Interfaces**:
  * **WAN (`vtnet0`)**: Connected to `stuWan`, with the IP `172.31.90.27`. This is our gateway to the outside world.
  * **MGM (`vtnet1`)**: Connected to `stuMgm`, with the IP `172.31.80.227`. We access the pfSense web interface through this interface.
  * **VMNET (`vtnet2`)**: Connected to `stuVmNet`. This physical interface serves as a "trunk" for our VLANs.
  * **LAN_VMs (VLAN 270 on `vtnet2`)**: A virtual interface for our VM network, with the IP `10.27.0.254`. It acts as the gateway for all VMs on this network.
* **Active Services**:
  * **DHCP Server**: Enabled on the `OPT2` interface, distributing addresses in the `10.27.0.50` to `10.27.0.100` range.

#### **b) Hypervisor: `hyps2701`**

* **System**: Proxmox Virtual Environment
* **Role**: This is our virtualisation server. It will host all our future virtual machines (web servers, domain controllers, etc.).
* **Network Configuration**:
  * **Management Interface (`vmbr0`)**: Has the IP `172.31.80.27` on the management network, allowing us to administer it via the web interface at `https://172.31.80.27:8006`.
  * **VMs Bridge (`vmnets`)**: A Linux bridge configured in "VLAN aware" mode and connected to the physical interface on the `stuVmNet` network. It acts as a virtual switch for our VMs.
* **Storage Configuration**:
  * **ZFS Pool (`zfs-data`)**: A primary storage volume configured as a **mirror (RAID 1)** using two 16GB virtual hard disks. Our VMs' disks will be stored here to ensure redundancy.
  * **Local Storage (`local`)**: Used to store ISO images (like the Debian one we downloaded) and backups.

### **5. Current Status and Validation**

The basic infrastructure is currently **operational**. Communication between our Proxmox hypervisor and our pfSense firewall via VLAN 270 has been **successfully validated** with a ping test.

We have a sound network foundation and a ready-to-use hypervisor with redundant storage. The next step is to deploy our first virtual machine on this platform.

## **Procedures**

### **Part 1: Deploying and Configuring our pfSense Firewall (`fwns2701`)**

For this first part, our objective is to set up the main router for our infrastructure. It will manage external access and the various internal networks we will create.

#### **A. Prerequisites and Connection**

1. **Accessing the Environment**: To begin, we connected via RDP from a machine at EPHEC to our group's jump server (group 27). The address we used is `193.190.65.82:33896` (if that does not work, the address `193.190.65.82:33894` must be used).
2. **Accessing Proxmox**: Once on the jump server, we opened a browser to the address `https://hyp-01.lab.ephec-ti.be`.
3. **Logging In**: We logged in with our credentials:
    * User: `stu27`
    * Password: `Test1234!` (We have, of course, changed it to `********************`)

#### **B. pfSense Installation (via the Proxmox Console)**

1. **Starting Up**: We powered on our virtual machine `fwns2701` via <https://hyp-01.lab.ephec-ti.be>.
2. **Identifying Interfaces**: We checked the `Hardware` tab of the VM to identify the virtual networks (`bridge`) connected to each interface:
    * `net0` is on `stuWan` (this will be our WAN interface).
    * `net1` is on `stuMgm` (this will be our Management interface).
    * `net2` is on `stuVmNet` (this will be the network for our future VMs).

<img alt="image" src="https://github.com/user-attachments/assets/3ab4e883-b582-4d8a-9341-aec962512d69" />

3. **Launching the Installation**: In the VM's console, we followed the installer:
    * Accepted the terms of use.
    * Chose "Install".
    * We continued with the default options until the end.
4. **Rebooting**: Once the installation was complete, we chose `Reboot`.

#### **C. Initial pfSense Configuration (via the Console)**

After the reboot, we configured the interfaces from the console.

1. **VLAN Assignment**: pfSense asked if we wanted to configure VLANs; we answered `n` (no).
2. **Interface Assignment**: We assigned them as follows:
    * **WAN** interface: `vtnet0` (corresponding to `net0`).
    * **LAN** interface: `vtnet1`.
    * Optional **OPT1** interface: `vtnet2`.
    * We then confirmed this choice.

<img alt="Capture d'écran 2025-10-23 171917" src="https://github.com/user-attachments/assets/30607e02-32da-40c5-9ec7-9c8383b7b1d1" />

3. **IP Address Configuration**:
    * From the main menu, we chose option `2) Set interface(s) IP address`.
    * **Configuring the WAN interface (1)**:
        * Configure IPv4 address via DHCP? -> `n`
        * Enter the new WAN IPv4 address -> `172.31.90.27/24`
        * Enter the new WAN IPv4 upstream gateway address -> `172.31.90.254`
        * Configure IPv6? -> `n`
        * Enable DHCP server on WAN? -> `n`
    * **Configuring the LAN interface (2)**:
        * Configure IPv4 address via DHCP? -> `n`
        * Enter the new LAN IPv4 address -> `172.31.80.227/24`
        * For the Gateway, we simply pressed `Enter`.
        * Configure IPv6? -> `n`
        * Enable DHCP server on LAN? -> `n`

<img alt="image" src="https://github.com/user-attachments/assets/4605b5cb-936a-4b45-b374-b768c737e7f2" />

#### **D. Advanced pfSense Configuration (via the Web Interface)**

We connected to the web interface at `http://172.31.80.227` from the jump server, using the default credentials: `admin` / `pfsense`.

1. **Renaming Interfaces**:
    * In `Interfaces > Assignments`, we renamed `LAN` to `MGM` and `OPT1` to `VMNET` to make it clearer for us.

<img alt="image" src="https://github.com/user-attachments/assets/25ff8c75-bf2e-415e-bf30-1dcf864027d7" />

2. **Creating the VLAN for our VMs**:
    * We went to `Interfaces > Assignments`, on the `VLANs` tab, and clicked `Add`.
    * Parent Interface: `VMNET`.
    * VLAN Tag: `270` (`GID0` format for our group 27).
    * We saved the changes.
3. **Creating and Enabling our new "VMs LAN" Interface**:
    * Back in `Interfaces > Assignments`, we added the VLAN we had just created as a new interface (`OPT2`).
    * We clicked on `OPT2` to configure it:
        * Ticked `Enable interface`.
        * Description: `OPT2`.
        * IPv4 Configuration Type: `Static IPv4`.
        * IPv4 Address: `10.27.0.254/24`.
        * We saved and applied the changes.

<img alt="image" src="https://github.com/user-attachments/assets/de7876a4-c9e3-4df6-a626-39d42efd5919" />

4. **Enabling DHCP for our VMs**:
    * In `Services > DHCP Server`, on the `OPT2` tab, we enabled the service.
    * We defined an address range from `10.27.0.50` to `10.27.0.100` and saved.
    * In `System > Advanced > Networking`, we chose `Kea DHCP` as the `Server Backend`.

<img alt="image" src="https://github.com/user-attachments/assets/d880dafa-44b2-447a-a0b4-efae9ed46911" />

5. **Creating the Firewall Rule**:
    * In `Firewall > Rules`, on the `OPT2` tab, we added a `Pass` rule for the `Any` protocol from any source to any destination, to allow all traffic for the time being.
    * We saved and applied the changes.

<img alt="image" src="https://github.com/user-attachments/assets/f5719487-20ef-4963-b749-aa614f3df730" />

---

### **Part 2: Installing our Proxmox (`hyp2701`)**

Now that our pfSense router is ready, we will move on to the second major step: installing our own Proxmox hypervisor.

#### **A. Launch and Installation**

1. On `hyp-01.lab.ephec-ti.be`, we will start our `hyp2701` VM.
2. We will launch the installation via the console by choosing the graphical option (`Install Proxmox VE (Graphical)`).
3. When selecting the disk, we will be careful to choose the 8GB disk.

#### **B. Network Configuration (during installation)**

This is the most crucial step, where we need to be attentive.

1. **Management Interface**: We have already identified in the VM's `Hardware` tab the network card connected to the **`stuMgm`** bridge. This is the one we will select.
2. **IP Parameters**: Here is the information we will enter:
    * **Hostname (FQDN)**: `hyps2701.lab.ephec-ti.be`
    * **IP Address**: `172.31.80.27/24`
    * **Gateway**: `172.31.80.254`
    * **DNS Server**: `172.31.80.254`

<img alt="Capture d’écran du 2025-10-23 15-59-01" src="https://github.com/user-attachments/assets/2b156f95-84c7-4fbb-b8ff-99a4fe2a4873" />

<img alt="Capture d’écran du 2025-10-23 15-59-16" src="https://github.com/user-attachments/assets/9ab73776-f217-47cb-bf8a-2feb8ca70788" />

#### **C. First Login and Proxmox Configuration**

Once the installation is complete and the machine has rebooted, we will connect to our own Proxmox instance to configure it.

1. **Accessing our Proxmox**: From the jump server, we open a new browser tab and connect to our hypervisor's management address: `https://172.31.80.27:8006`.
    * **Security Note**: The browser will display a security warning because the SSL certificate is self-signed. We click "Advanced" and then "Proceed to..." to accept the risk.
2. **Logging In**: We use the `root` user and the password we set during the installation.

<img alt="Capture d’écran du 2025-10-23 16-09-51" src="https://github.com/user-attachments/assets/12a6dde4-1dd8-4c7d-9db7-499951701757" />

#### **D. Configuring the Network for VMs**

Our first configuration task is to create the virtual network that will host our future VMs. This network needs to understand VLANs to communicate with our pfSense.

1. **Navigation**: In the left-hand menu, we select our server `hyps2701`, then go to `System > Network`.
2. **Creating the Linux Bridge**:
    * We click `Create > Linux Bridge`.
    * We fill in the fields as follows:
        * **Name**: `vmnets`
        * **VLAN aware**: We tick this box. This is the most important option as it enables VLAN tag recognition.
        * **Bridge ports**: We enter the name of the physical network interface connected to the `stuVmNet` network. To find this, we can check the `Hardware` tab of our `hyp2701` VM (on the main `hyp-01` hypervisor) to see which interface (`net0`, `net1`, etc.) corresponds to this network. It will likely be `ens19` or a similar name.
        * We leave the IP and Gateway fields empty, as this bridge only serves as a virtual switch.

<img alt="Capture d’écran du 2025-10-23 16-13-04" src="https://github.com/user-attachments/assets/4d65805d-ddc5-4052-96b2-6462039b6849" />

<img alt="Capture d’écran du 2025-10-23 16-17-56" src="https://github.com/user-attachments/assets/06347997-822b-4346-9b06-0415b318010d" />

3. **Applying the Configuration**: After creating the bridge, a red note appears at the top of the page. **It is crucial to click `Apply Configuration`** for the changes to take effect.

#### **E. Configuring our Storage**

We will now configure our storage space for VMs using ZFS in a mirror (RAID 1) to ensure data redundancy.

1. **Creating the ZFS Volume**:
    * We select our server `hyps2701`, then go to `Disks > ZFS`.
    * We click `Create: ZFS`.
    * In the new window:
        * **Name**: We will name it `zfs-data` (or another clear name).
        * **RAID Level**: We choose `Mirror`.
        * **Disks**: We tick the two available 16G disks (e.g., `/dev/vdb` and `/dev/vdc`).
    * We click `Create`. Proxmox will prepare the disks and create the ZFS pool.

<img alt="Capture d’écran du 2025-10-23 16-20-11" src="https://github.com/user-attachments/assets/fffb3070-d32c-4756-9736-02ccdd47c170" />

2. **Downloading the Debian ISO Image**:
    * To install our VMs, we need an installation image. We will download it directly onto Proxmox.
    * In the left-hand menu, we select the `local (hyps2701)` storage, then `ISO Images`.
    * We click `Download from URL`.
    * We paste the URL for the Debian Netinstall image: `https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso` (Note: the version may change, but the link structure remains similar).
    * We click `Query URL` and then `Download`.

<img alt="Capture d’écran du 2025-10-23 16-22-35" src="https://github.com/user-attachments/assets/015f5085-c369-4cc2-bb7a-c186a77e475e" />

#### **F. Network Configuration Validation (VLAN)**

It's time to test! We will verify that our Proxmox can communicate with our pfSense through the VLAN we have configured.

1. **Creating the VLAN Interface on Proxmox**:
    * We return to `System > Network`.
    * We click `Create > VLAN`.
    * We configure the interface as follows:
        * **Name**: `vmnets.270` (the `interface.VLAN_ID` naming is a convention).
        * **VLAN Tag**: `270`.
        * **VLAN raw device**: `vmnets` (the bridge we created just before).
        * **IPv4/CIDR**: `10.27.0.253/24` (a free IP on our VM network for testing).
    * We click `Create`, and then we do not forget to click **`Apply Configuration`**.

<img alt="Capture d’écran du 2025-10-23 16-25-21" src="https://github.com/user-attachments/assets/c4b1ce70-b329-41be-9466-7f21b368ce57" />

> Note: do not forget to `Apply Configuration` and check that the `Active` status is `Yes` next to `vmnets.270`.

2. **Connectivity Test (Ping)**:
    * We select our server `hyps2701` and open the `>_ Shell`.
    * In the terminal, we run the ping command to the pfSense gateway on this VLAN:

        ```bash
        ping 10.27.0.254
        ```

    * If we receive replies, it's a success! This means our "VLAN aware" bridge on Proxmox and our VLAN interface on pfSense are communicating perfectly.

<img alt="image" src="https://github.com/user-attachments/assets/1e7b65f4-bdef-4045-9279-740e9d2bbed8" />

Our Proxmox hypervisor is now ready and validated. We have a functional network and redundant storage. The next step will be to deploy our very first Debian virtual machine.

3. **Testing a VM Launch**
    * We click on `Create VM` and then enter the configuration as follows:

<img alt="Capture d’écran du 2025-10-23 17-44-24" src="https://github.com/user-attachments/assets/e7d82479-f982-4ef8-b76c-e41eaaeac829" />

<img alt="Capture d’écran du 2025-10-23 17-44-27" src="https://github.com/user-attachments/assets/f9beda18-4fe3-4554-9548-f18c2da0c676" />

<img alt="Capture d’écran du 2025-10-23 17-44-36" src="https://github.com/user-attachments/assets/5376498d-d23d-4265-a0d3-040d4b630e43" />

<img alt="Capture d’écran du 2025-10-23 17-51-57" src="https://github.com/user-attachments/assets/33f7854f-f26b-4141-82c3-c15819d8dccd" />

<img alt="Capture d’écran du 2025-10-23 17-52-05" src="https://github.com/user-attachments/assets/0bd5b994-53d4-4697-8d23-ba679dbca2d8" />

    * We configure the VM and can test the connection by performing a search on Google.

<img alt="Capture d’écran du 2025-10-23 18-09-03" src="https://github.com/user-attachments/assets/6cc04580-213a-48ac-9b36-5325cc83992a" />
