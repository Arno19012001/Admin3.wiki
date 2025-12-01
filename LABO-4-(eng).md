# **Lab 4 Documentation - Group 27**

**Authors:** Arno Stärkel and Clément Vier
**Date:** 23/11/2025

## Infrastructure

### **1. Introduction and Objective**

This document describes the evolution of our Active Directory infrastructure. After deploying a first Domain Controller (DC), the goal is now to ensure **High Availability** and directory service resilience.

We deployed a **second Domain Controller** (`dcss2702`) to replicate the directory. Then, we conducted a series of tests by simulating a failure of the primary controller (`dcss2701`) to observe and understand the impact of **FSMO** (Flexible Single Master Operations) role unavailability.

### **2. Network Diagram**

![labo04](https://github.com/user-attachments/assets/6f5f3230-9249-432c-b4de-e0f3c7fa35e7)

### **3. IP Addressing Plan**

The addressing plan now includes the second domain controller for redundancy.

| Network (Logical Name) | Description | Network Address / CIDR | Notable Static Addresses |
| :--- | :--- | :--- | :--- |
| **Management (`stuMgm`)** | Administration. | `172.31.80.0/24` | `172.31.80.27` & `.127` |
| **AD Servers (`VLAN 271`)** | DC Network. | `10.27.1.0/24` | `10.27.1.1` (dcss2701 - DC1) <br> **`10.27.1.2` (dcss2702 - DC2)** |
| **AD Clients (`VLAN 272`)** | Client Network. | `10.27.2.0/24` | `DHCP` <br> `10.27.2.254` (GW) |

### **4. Description of Active Components**

**Domain Controllers (Windows Server 2025)**

* **`dcss2701` (DC1)**:
  * Role: Primary Domain Controller, DNS, DHCP.
  * Initial holder of the 5 FSMO roles.
* **`dcss2702` (DC2)**:
  * **New:** Additional server promoted to domain controller.
  * Role: Directory replication, Secondary DNS.
  * IP: `10.27.1.2` (Primary DNS pointing to `10.27.1.1`).

---

## Step 1: Deployment of the Second Domain Controller (`dcss2702`)

To ensure redundancy, we installed a second Windows Server 2025 virtual machine.

### 1. IP Configuration and Domain Join

The machine was configured with a static IP (`10.27.1.2`) and DC1 as the DNS server. It was then joined to the existing `groupe-27.lab` domain.

<img alt="config_dc02_01" src="https://github.com/user-attachments/assets/7082670a-652c-4a91-a666-c1661a1eb683" />
<img alt="config_dc02_02" src="https://github.com/user-attachments/assets/5c1e2976-2f2c-41de-a53a-84f7594942aa" />

### 2. Role Installation and Promotion

We installed the AD DS and DNS roles via Server Manager. During promotion, we selected the option **"Add a domain controller to an existing domain"**.

<img alt="config_dc02_03" src="https://github.com/user-attachments/assets/89822040-4f42-4558-89e6-3757e24da563" />
<img alt="config_dc02_04" src="https://github.com/user-attachments/assets/47c625ae-0f58-45d1-a715-c32abb21b038" />

The wizard configured replication from any available domain controller (here, `dcss2701`).

<img alt="config_dc02_05" src="https://github.com/user-attachments/assets/86b60b4b-aa42-4561-91e2-a3d38639aa5a" />
<img alt="config_dc02_06" src="https://github.com/user-attachments/assets/85ebc3a6-8b51-4fb4-bbf9-6749d8ccb134" />
<img alt="config_dc02_07" src="https://github.com/user-attachments/assets/5e1a551e-53c4-4640-95f2-73e95ad35e37" />

### 3. Verification

After rebooting, we verified the health of the new controller and the presence of both servers in the "Active Directory Users and Computers" console.

<img alt="config_dc02_08" src="https://github.com/user-attachments/assets/eb89e020-6a48-4cca-932f-4faba0973d42" />
<img alt="config_dc02_09" src="https://github.com/user-attachments/assets/4ca84e31-7378-4d97-b091-b164fb280200" />
<img alt="config_dc02_10" src="https://github.com/user-attachments/assets/f33a45a8-4987-4b30-a4fe-baaf448f2ff5" />

---

## Step 2: FSMO Role Tests (Failure Simulation)

Active Directory uses 5 unique roles called FSMO. By default, they are all held by the first DC (`dcss2701`).
We verified their initial location with the command `netdom query fsmo`.

<img alt="fsmo_01" src="https://github.com/user-attachments/assets/550ff0ba-8185-4122-99e5-5dd5ba2262e9" />

**Test scenario:** We shut down DC1 (`dcss2701`) and attempted to perform operations requiring these roles from DC2 (`dcss2702`) to observe the errors.

### 1. Schema Master Test

This role manages the directory structure. To test it, we registered the `schmmgmt.dll` DLL and opened the Schema MMC console.
**Result:** Unable to connect to the schema controller or modify an attribute.

<img alt="fsmo_schemaMaster_01" src="https://github.com/user-attachments/assets/5fb0fecc-219b-413c-99e1-afc420abf4d2" />
<img alt="fsmo_schemaMaster_02" src="https://github.com/user-attachments/assets/721fa21e-f390-4094-9cd4-3a08d44974b6" />
<img alt="fsmo_schemaMaster_03" src="https://github.com/user-attachments/assets/51cc7ee9-8499-41e4-aca2-7ef387565e56" />
<img alt="fsmo_schemaMaster_04" src="https://github.com/user-attachments/assets/9e5cc2a9-4459-4afe-80fa-6361b650ce43" />
<img alt="fsmo_schemaMaster_05" src="https://github.com/user-attachments/assets/aaa54600-b903-44fa-a0e4-a4b69f2d021d" />

### 2. Domain Naming Master Test

This role ensures domain name uniqueness within the forest.
**Result:** In the "Active Directory Domains and Trusts" console, access to the operations master fails, preventing the addition of new domains to the forest.

<img alt="fsmo_domainNamingMaster_01" src="https://github.com/user-attachments/assets/5bc1c90d-19a6-4100-9454-cdba3dafdb99" />
<img alt="fsmo_domainNamingMaster_02" src="https://github.com/user-attachments/assets/b94473d5-016e-4987-9dcd-29579781491d" />
<img alt="fsmo_domainNamingMaster_03" src="https://github.com/user-attachments/assets/367c2564-54dd-4e25-826d-c01b1db3a2ce" />

### 3. RID Master Test

The RID Master allocates blocks of identifiers (SIDs) to DCs.
**Result:** We have created a dozen users, but no errors have been raised. This is because each domain controller has its own RID pool. As long as its RID pool is not empty, `dcss2702` does not need to request new RIDs from the RID Master.

<img alt="fsmo_RIDMaster_01" src="https://github.com/user-attachments/assets/3b1a18d7-1234-4e96-9f28-c29987cf3d5d" />
<img alt="fsmo_RIDMaster_02" src="https://github.com/user-attachments/assets/32423652-c880-44a8-917d-e38b3f2ba12f" />
<img alt="fsmo_RIDMaster_03" src="https://github.com/user-attachments/assets/60c4c4e7-0f48-427f-9b0f-68a208d5756f" />
<img alt="fsmo_RIDMaster_04" src="https://github.com/user-attachments/assets/ff3e2235-944b-4c20-99c6-21910ba92c8c" />
<img alt="fsmo_RIDMaster_05" src="https://github.com/user-attachments/assets/7529c210-2c87-4cd6-a633-339f183a0d14" />
<img alt="fsmo_RIDMaster_06" src="https://github.com/user-attachments/assets/83c826ee-bfad-4aaf-9139-b49eddc10f7d" />

### 4. PDC Emulator Test

This is the most critical role (time, passwords, GPO).
**Result:** When attempting to edit a Group Policy Object (GPO) via the management console, we received an error indicating that the controller holding the PDC role is unavailable.

<img alt="fsmo_PDCEmulator_01" src="https://github.com/user-attachments/assets/d7f39312-deeb-4b87-be59-f0857bcef601" />
<img alt="fsmo_PDCEmulator_02" src="https://github.com/user-attachments/assets/9a7439b3-d49f-488e-a13e-d2686f724213" />
<img alt="fsmo_PDCEmulator_03" src="https://github.com/user-attachments/assets/8f3fa951-65fb-45fe-ae56-36241cbad454" />

### 5. Infrastructure Master Test

This role manages object references between different domains (e.g., a user from Domain A who is a member of a group in Domain B).

**Test Protocol:**
To test this role, we temporarily created a child domain (`test.groupe-27.lab`) and a user "Bob" in this subdomain. We added "Bob" to a global group in the parent domain.

**Result:**
When DC1 (the role holder) is turned off, DC2 can no longer correctly resolve the user name "Bob" in the group. Instead of the username, the interface may display a raw SID (Security Identifier) or obsolete information, as the Infrastructure Master is no longer present to translate between domains.

---

## Step 3: Role Failover

To ensure service continuity during planned maintenance of DC1, we proceeded to **transfer** the FSMO roles to DC2 (`dcss2702`).

*(Note: Transfer occurs when both servers are online. In case of permanent failure, it would be called "Seizing").*

### 1. Transfer of RID, PDC, and Infrastructure Roles

From the **Active Directory Users and Computers** console on DC2:

1. Right-click on the domain > **Operations Masters**.
2. For each tab, we clicked **Change** to transfer the role from DC1 to DC2.

<img alt="fsmo_failover_01" src="https://github.com/user-attachments/assets/5e70b64d-fd57-492e-bebd-82964c8e2682" />
<img alt="fsmo_failover_02" src="https://github.com/user-attachments/assets/c96fb5e1-be24-4718-a0c6-905fb9b9bcfb" />

A success confirmation is displayed for each transferred role.

<img alt="fsmo_failover_03" src="https://github.com/user-attachments/assets/5f9f1d67-4e98-4faf-90da-445d645d9103" />
<img alt="fsmo_failover_04" src="https://github.com/user-attachments/assets/4853f7a6-22f7-4f6b-84a3-34ee6001629d" />

### 2. Transfer of Domain Naming Master

This operation is performed from the **Active Directory Domains and Trusts** console via the same "Operations Master" menu.

<img alt="fsmo_failover_05" src="https://github.com/user-attachments/assets/7b1d162e-8026-4abd-930c-2530d8283560" />

### 3. Final Verification

Once the operations were completed, we used the `netdom query fsmo` command on DC2 to confirm that **`dcss2702` now holds the roles**.

<img alt="fsmo_failover_06" src="https://github.com/user-attachments/assets/576913d2-8385-4e6f-8890-1e091fa3dd2f" />
<img alt="fsmo_failover_07" src="https://github.com/user-attachments/assets/7dccc833-8a2d-47b9-977f-1d15be9d22e1" />

---

## Step 4: Complete FSMO Role Transfer Procedure

In a professional context, it is common to need to migrate all FSMO roles to a new server (for example, when decommissioning an old Domain Controller). Here are the two methods to perform this operation.

### Method 1: Via PowerShell (Recommended)

This is the fastest and most reliable method to transfer all 5 roles in a single command.

1. Open PowerShell as **Administrator** on the destination Domain Controller (or any domain member with RSAT tools installed).
2. Run the following command (replacing `dcss2702` with the target server name):

    ```powershell
    Move-ADDirectoryServerOperationMasterRole -Identity "dcss2702" -OperationMasterRole 0,1,2,3,4
    ```

    *Number Legend:*

    * `0` : PDCEmulator
    * `1` : RIDMaster
    * `2` : InfrastructureMaster
    * `3` : SchemaMaster
    * `4` : DomainNamingMaster

3. Confirm the operation by typing `Y` (Yes) or `A` (Yes to All).

### Method 2: Via Graphical User Interface (GUI)

This method requires using three different consoles.

**1. For RID, PDC, and Infrastructure roles:**

* Console: **Active Directory Users and Computers**.
* Right-click on the domain > **Operations Masters**.
* Tabs: RID, PDC, Infrastructure.
* Action: Click **Change** on each tab.

**2. For Domain Naming Master role:**

* Console: **Active Directory Domains and Trusts**.
* Right-click on the root "Active Directory Domains and Trusts" > **Operations Master**.
* Action: Click **Change**.

**3. For Schema Master role (Special Case):**
This role is hidden by default to prevent accidental modifications.

* **Prerequisite:** Open a Command Prompt (CMD) as Admin and type: `regsvr32 schmmgmt.dll` (A success message should appear).
* Open an empty MMC console (`Windows + R` > type `mmc`).
* File > **Add/Remove Snap-in**.
* Select **Active Directory Schema** and add it.
* Right-click on the "Active Directory Schema" root > **Operations Master**.
* Action: Click **Change**.

---

## Q&A

**1. What are the impacts of each FSMO role crashing?**

* **Schema Master:** Low short-term impact for users. Administrators can no longer modify the AD schema (e.g., installing Exchange or updating the forest functional level).
* **Domain Naming Master:** Low short-term impact. It becomes impossible to add or remove domains in the forest.
* **RID Master:** Medium impact. Other DCs have a pool of RIDs in reserve. Once this pool is exhausted, it becomes impossible to create new objects (users, computers) in the domain.
* **PDC Emulator:** **High and immediate impact.** Users may experience login failures (passwords changed recently), account lockouts, and time desynchronization (Time Server). Editing GPOs also becomes impossible.
* **Infrastructure Master:** No impact in a single-domain environment. In a multi-domain environment, groups will not correctly reflect members coming from other domains (issues with displaying names vs. SIDs).

**2. What strategies could you put in place to minimize these impacts in an organization?**

1. **Redundancy (Multi-DC):** Always deploy at least two Domain Controllers to ensure authentication continuity (LDAP/Kerberos) and DNS resolution even if an FSMO role is unavailable.
2. **Backup and Recovery:** Perform regular System State backups to be able to restore the directory in case of corruption.
3. **Transfer and Seizing:**
    * In case of maintenance: Properly transfer the roles.
    * In case of permanent crash: "Seize" the roles on the surviving DC via PowerShell or `ntdsutil` to restore full service.
4. **Strategic Placement:** Place the **PDC Emulator** role on the most performant and reliable server, as it is the most solicited role.
5. **Monitoring:** Implement active monitoring of AD services to quickly detect DC unavailability and act before RID pools are empty or clocks drift.

## Conclusion

This laboratory allowed us to implement redundancy for our Active Directory via a second controller. The failure simulation tests highlighted the critical importance of FSMO roles for domain administration (domain creation, schema modification, GPO management), although user authentication continues to function thanks to the second DC.