# **Documentation du labo 3 - Groupe 27**

**Auteurs:** Arno Stärkel et Clément Vier
**Date de rédaction:** 14/11/2025

## Infrastructure

### **1. Introduction et Objectif**

Ce document décrit l'état de notre infrastructure pour le troisième laboratoire. Après avoir établi la haute disponibilité via un cluster Proxmox et un stockage partagé (SAN), nous nous concentrons désormais sur la couche **service et annuaire**.

L'objectif est de déployer un environnement **Microsoft Active Directory** complet sur Windows Server 2025. Cela implique une modification de la segmentation réseau (nouveaux VLANs) et une réorganisation du stockage local pour accueillir les images ISO volumineuses nécessaires à l'installation de Windows.

### **2. Schéma Réseau**

*(Insérer ici le schéma réseau mis à jour incluant les VLANs 271 et 272 si disponible, sinon garder celui du cluster en mentionnant l'ajout logique des VLANs)*

### **3. Plan d'Adressage IP**

Le plan d'adressage a été étendu pour inclure les sous-réseaux dédiés aux services Active Directory et aux clients Windows, assurant une isolation logique.

| Réseau (Nom logique) | Description | Adresse Réseau / CIDR | Adresses Statiques Notables |
| :--- | :--- | :--- | :--- |
| **Management (`stuMgm`)** | Administration des hyperviseurs. | `172.31.80.0/24` | `172.31.80.27` (hyps2701) <br> `172.31.80.127` (hyps2702) |
| **Stockage (`stuSan`)** | Trafic iSCSI. | `10.250.0.0/24` | `10.250.0.27` & `.127` |
| **Migration (`stuMig`)** | Migration des VMs (Cluster). | `10.250.1.0/24` | `10.250.1.27` & `.127` |
| **Servers AD (`VLAN 271`)** | **Nouveau :** Réseau dédié aux serveurs (DC). | `10.27.1.0/24` | `10.27.1.1` (dcss2701 - DC) <br> `10.27.1.254` (GW pfSense) |
| **Clients AD (`VLAN 272`)** | **Nouveau :** Réseau pour les postes clients. | `10.27.2.0/24` | `DHCP` (Plage dynamique) <br> `10.27.2.254` (GW pfSense) |
| **WAN (`stuWan`)** | Accès externe. | `172.31.90.0/24` | `172.31.90.27` (WAN pfSense) |

### **4. Description des Composants Actifs**

**Cluster Proxmox : `cluster-27`**

* **Nœuds** : `hyps2701` et `hyps2702`.
* **Réseau** : Configuration inchangée des bridges (`vmbr0`, `vmNet`, `san`, `mig`), mais le bridge `vmNet` transporte désormais les tags VLAN **271** et **272**.
* **Passerelle (Gateway)** : Machine virtuelle **pfSense** gérant le routage inter-VLAN et le pare-feu entre les zones Servers, Clients et WAN.

**Configuration du Stockage (Mise à jour Labo 3)**

* **Stockage Local (Modifié)** :
  * Le stockage ZFS local précédent a été supprimé pour libérer de l'espace.
  * Un nouveau stockage de type **Directory** a été créé sur le disque local des hyperviseurs pour stocker les images ISO volumineuses (Windows Server 2025, VirtIO).
* **Stockage Partagé (`lvm-san-27`)** : Toujours actif pour les disques des VMs, assurant la continuité de service.

**Nouvelles Machines Virtuelles (Windows)**

* **`dcss2701` (Domain Controller)** :
  * **OS** : Windows Server 2025.
  * **Rôle** : Contrôleur de domaine, DNS, DHCP.
  * **IP** : `10.27.1.1` (VLAN 271).
* **Poste Client** :
  * **OS** : Windows Server 2025 (Rôle station de travail).
  * **Rôle** : Client membre du domaine `groupe-27.lab`.
  * **IP** : Dynamique (VLAN 272).

---


## Introduction

Ce document détaille la procédure complète pour la mise en place d'une infrastructure Active Directory sur Windows Server 2025. L'objectif est de déployer un contrôleur de domaine, de configurer les services essentiels (DNS, DHCP), de gérer les objets Active Directory et de mettre en œuvre des stratégies de groupe (GPO) pour une gestion centralisée du domaine.

## Prérequis : Configuration de l'environnement Proxmox

Avant de déployer les machines virtuelles, l'environnement de virtualisation Proxmox a été préparé.

### 1. Modification du Stockage

Pour accueillir les images ISO volumineuses, l'espace de stockage a été réconfiguré :

1. Suppression de la pool de stockage ZFS existante après avoir vérifié qu'elle était vide.
2. Nettoyage (Wipe) des disques physiques correspondants.
3. Création d'un nouvel espace de stockage de type "Directory" au niveau du Datacenter, en s'assurant que le contenu de type "ISO image" soit activé.

<img alt="Création du répertoire sur l'hyperviseur" src="https://github.com/user-attachments/assets/6b7ae38e-3aec-4836-9929-c06f59bc73d2" width="49%"/> <img alt="Configuration du répertoire sur l'hyperviseur" src="https://github.com/user-attachments/assets/88333371-46b8-40dc-b7f5-0b4a18fafde4" width="49%"/>
<img alt="Création du stockage au niveau du Datacenter" src="https://github.com/user-attachments/assets/8be9cb8b-590f-44f4-bbef-a1b779153890" width="49%"/> <img alt="Activation du contenu ISO" src="https://github.com/user-attachments/assets/866246aa-db9d-4647-ae52-db03b4bec5da" width="49%"/>

### 2. Création des VLANs

Deux subnets distincts ont été créés pour isoler le serveur et la station cliente :

* **VLAN 271** : Pour le serveur (10.27.1.0/24)
* **VLAN 272** : Pour le client (10.27.2.0/24)

Ces VLANs ont été configurés sur Proxmox et sur le pare-feu pfSense, où le service DHCP a été activé pour chaque interface, et une règle de pare-feu `pass any any` a été mise en place pour autoriser le trafic durant l'installation.

<img alt="Création du Linux VLAN 271 sur Proxmox" src="https://github.com/user-attachments/assets/ed61172f-5d5f-4198-a2d3-e02103fe4f4a" width="49%"/> <img alt="Création du Linux VLAN 272 sur Proxmox" src="https://github.com/user-attachments/assets/b63f1867-3029-4f00-ade4-19754524ac88" width="49%"/>
<img alt="Configuration des interfaces VLAN sur pfSense" src="https://github.com/user-attachments/assets/4c77bd0c-1d6c-4574-8bb8-5d1d6340ec75" width="49%"/> <img alt="Configuration du service DHCP sur pfSense" src="https://github.com/user-attachments/assets/cbf95e4a-9075-4941-baf5-ac865c62ef26" width="49%"/>

## Étape 1 : Déploiement du Contrôleur de Domaine (dcss2701)

### 1. Téléchargement des ISOs

Les deux images ISO nécessaires ont été téléchargées dans le stockage Proxmox :

* L'ISO d'installation de **Windows Server 2025**.
* L'ISO des pilotes **VirtIO** (`virtio-win.iso`) pour la compatibilité avec le matériel virtualisé.

<img alt="Téléchargement ISO Windows Server" src="https://github.com/user-attachments/assets/bc10ad30-6c49-4578-87ef-f27478cd81f8" width="49%"/> <img alt="Téléchargement ISO VirtIO" src="https://github.com/user-attachments/assets/e6a31c24-b6ab-42b7-9ae8-3f68adb615e8" width="49%"/>

### 2. Création et Installation de la VM

Une machine virtuelle a été créée avec les caractéristiques suivantes :

* **OS** : Windows Server 2025
* **Disque** : 50GB (SCSI, `virtio-scsi-single`)
* **CPU / Mémoire** : Adapté aux besoins
* **Réseau** : Type VirtIO, connecté au VLAN 271

Lors de l'installation, il a été nécessaire de charger manuellement les pilotes VirtIO depuis l'ISO pour que le disque d'installation soit reconnu. Les pilotes pour le réseau (`NetKVM`) et la gestion de la mémoire (`Balloon`) ont également été installés.

<img alt="Création de la VM - OS" src="https://github.com/user-attachments/assets/00bb6a42-3c88-4354-8877-c905d2f8fdd8" width="49%"/> <img alt="Création de la VM - Disque" src="https://github.com/user-attachments/assets/f20a6438-1895-4cfd-b801-88cafe793778" width="49%"/>
<img alt="Chargement du pilote de disque VirtIO" src="https://github.com/user-attachments/assets/c3544804-2a1c-42d6-93d5-ad60bc6a7537" width="49%"/> <img alt="Installation de Windows terminée" src="https://github.com/user-attachments/assets/c803b4b3-c207-41b7-938e-896b0c5f70c0" width="49%"/>

### 3. Configuration Initiale du Serveur

Après l'installation, les configurations de base suivantes ont été effectuées :

1. **Changement du nom de l'ordinateur** en `dcss2701`.
2. **Configuration du fuseau horaire** (Bruxelles, Amsterdam, etc.).
3. **Attribution d'une adresse IP statique** :
    * IP : `10.27.1.1`
    * Masque : `255.255.255.0`
    * Passerelle : `10.27.1.254`
    * DNS : `10.27.1.254` (temporairement, sera changé plus tard)
4. **Mise à jour du système** via Windows Update.
5. **Installation des pilotes manquants** via le gestionnaire de périphériques en utilisant l'ISO VirtIO.

<img alt="Configuration du nom du serveur" src="https://github.com/user-attachments/assets/c270349a-76c4-48df-8282-43d70d63cb0a" width="49%"/> <img alt="Configuration de l'adresse IP statique" src="https://github.com/user-attachments/assets/6b993364-6515-4c0e-9dd9-25bf4a32e9e8" width="49%"/>

## Étape 2 : Promotion en Contrôleur de Domaine

### 1. Installation des Rôles

Via le "Server Manager", les rôles suivants ont été ajoutés :

* **Active Directory Domain Services (AD DS)**
* **DNS Server**
* **DHCP Server**
* **File Server**

<img alt="Ajout des rôles AD DS" src="https://github.com/user-attachments/assets/0a7e6399-4533-43b1-abf3-92d05c94d04a" width="49%"/> <img alt="Ajout des rôles DNS, DHCP, File Server" src="https://github.com/user-attachments/assets/86a196e2-cc6d-4ba2-8eb2-59cc25788008" width="49%"/>

### 2. Promotion du Serveur

Une fois les rôles installés, le serveur a été promu en contrôleur de domaine :

1. L'option **"Add a new forest"** a été sélectionnée.
2. Le nom de domaine racine (FQDN) a été défini sur **`groupe-27.lab`**.
3. Le niveau fonctionnel de la forêt a été conservé sur **"Windows Server 2025"**.
4. Un mot de passe pour le mode de restauration des services d'annuaire (DSRM) a été défini.
5. Les autres options (NetBIOS, chemins des fichiers) ont été laissées par défaut.

Après l'installation et un redémarrage automatique, le serveur est devenu le premier contrôleur de domaine de la nouvelle forêt.

<img alt="Promotion en DC - Nouvelle forêt" src="https://github.com/user-attachments/assets/6a9d24ac-a835-470c-939c-6737332dd049" width="49%"/> <img alt="Configuration du nom de domaine" src="https://github.com/user-attachments/assets/fced1678-288a-4e36-ab98-b7c5bbb7d3d3" width="49%"/>

### 3. Vérification

La bonne installation et le fonctionnement du contrôleur de domaine ont été vérifiés avec les commandes `dcdiag` et `dcdiag /test:DNS`, qui ont toutes deux retourné un résultat positif.

## Étape 3 : Gestion d'Active Directory (ADUC)

La console **"Active Directory Users and Computers" (ADUC)** a été utilisée pour organiser la structure de base :

1. Création de trois **Unités d'Organisation (OUs)** à la racine du domaine :
    * `AD_users`
    * `AD_groups`
    * `AD_computers`
2. Création d'un **nouvel utilisateur** ("Clément") dans l'OU `AD_users`.
3. Création d'un **nouveau groupe de sécurité** ("students") dans l'OU `AD_groups`.
4. Ajout de l'utilisateur "Clément" comme **membre du groupe "students"**.

<img alt="Création des OUs" src="https://github.com/user-attachments/assets/78e19a70-7f6d-4093-be0b-81ae4f7d16f1" width="49%"/> <img alt="Création de l'utilisateur" src="https://github.com/user-attachments/assets/0ce34eaa-30a1-4a9d-b77e-f9936e1c6bda" width="49%"/>
<img alt="Création du groupe" src="https://github.com/user-attachments/assets/7731cfd3-b0cf-4494-a890-c2e1d99a6c9b" width="49%"/> <img alt="Ajout de l'utilisateur au groupe" src="https://github.com/user-attachments/assets/73b2d665-4a36-4940-a010-f491c9c783cc" width="49%"/>

## Étape 4 : Déploiement et Jonction du Poste Client

### 1. Création et Configuration

Une seconde VM Windows Server 2025 a été créée pour servir de poste client, connectée au **VLAN 272**. L'installation et la configuration des pilotes VirtIO ont suivi la même procédure que pour le serveur.

### 2. Jonction au Domaine

Pour joindre le domaine `groupe-27.lab` :

1. La configuration réseau du client a été modifiée pour utiliser le contrôleur de domaine comme **serveur DNS principal** (`10.27.1.1`).
2. Via les propriétés système (`System Properties > Change...`), la machine a été jointe au domaine `groupe-27.lab`, en fournissant les identifiants d'un administrateur de domaine.
3. Après un redémarrage, la machine cliente faisait partie du domaine.

<img alt="Configuration DNS du client" src="https://github.com/user-attachments/assets/dc3df06f-623d-4f27-b9d0-4dba9b9f08b1" width="49%"/> <img alt="Jonction au domaine" src="https://github.com/user-attachments/assets/c49da780-fad5-4d66-a9c3-b5d1b206a4d3" width="49%"/>

### 3. Vérification

Sur le contrôleur de domaine, l'objet ordinateur du client est apparu dans le conteneur "Computers". Il a été déplacé manuellement vers l'OU `AD_computers`. Enfin, une connexion sur le poste client a été établie avec succès en utilisant le compte de domaine `groupe-27\Clément`.

<img alt="Déplacement de l'objet ordinateur" src="https://github.com/user-attachments/assets/30320aba-c26b-429d-bdd7-a069aac14c63" width="49%"/> <img alt="Connexion avec l'utilisateur du domaine" src="https://github.com/user-attachments/assets/a3989e5c-bc68-4175-b889-dd2abafac31b" width="49%"/>

## Étape 5 : Gestion centralisée avec les Stratégies de Groupe (GPO)

Une stratégie de groupe unifiée a été créée pour appliquer des configurations communes à l'ensemble du domaine.

1. **Création de la GPO** : Dans la console "Group Policy Management", une nouvelle GPO nommée "Unified Domain Policy" a été créée et liée à la racine du domaine `groupe-27.lab`.

    <img alt="Création et liaison de la GPO" src="https://github.com/user-attachments/assets/8709f7bd-c42d-4668-907d-b3c20b9ede32" width="49%"/> <img alt="GPO liée au domaine" src="https://github.com/user-attachments/assets/67672380-0aee-4ff3-91fe-2545e79caf0f" width="49%"/>

2. **Configuration des paramètres NTP** : Pour assurer la synchronisation de l'heure dans tout le domaine.
    * Chemin : `Computer Configuration > Policies > Administrative Templates > System > Windows Time Service > Time Providers`
    * Paramètre : `Configure Windows NTP Client` activé, avec `pool.ntp.org,0x9` comme serveur NTP.

    <img alt="Configuration NTP" src="https://github.com/user-attachments/assets/cd501a57-1866-4908-bd4b-0b19c9c783b5" width="49%"/> <img alt="Paramètres du client NTP" src="https://github.com/user-attachments/assets/40eb632d-0a37-490c-b666-21d1262bbda5" width="49%"/>

3. **Configuration de la politique de complexité des mots de passe** : Pour renforcer la sécurité des comptes.
    * Chemin : `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy`
    * Paramètres : `Password must meet complexity requirements` activé, et `Minimum password length` défini à 10 caractères.

    <img alt="Politique de complexité du mot de passe" src="https://github.com/user-attachments/assets/91f3d19b-e93a-4af7-94d4-529a11bab3cc" width="49%"/> <img alt="Longueur minimale du mot de passe" src="https://github.com/user-attachments/assets/85922014-4367-4118-8dd8-b7187e899a88" width="49%"/>

4. **Autorisation des connexions RDP pour le groupe "Students"** : Pour permettre aux membres de ce groupe de se connecter à distance.
    * **Droit d'ouverture de session** :
        * Chemin : `Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment`
        * Paramètre : `Allow log on through Remote Desktop Services` configuré pour inclure le groupe `students`.
    * **Activation du RDP et règle de pare-feu** :
        * Chemin : `Computer Configuration > Policies > Administrative Templates > Windows Components > Remote Desktop Services > ... > Connections` pour activer le RDP.
        * Chemin : `... > Security Settings > Windows Defender Firewall > ... > Inbound Rules` pour autoriser le trafic RDP (port 3389).

    <img alt="Autorisation de connexion RDP" src="https://github.com/user-attachments/assets/e448a097-f52e-41f4-96c2-c6ee1bfeac5b" width="49%"/> <img alt="Ajout du groupe 'students'" src="https://github.com/user-attachments/assets/13ff9067-978a-4bab-abdc-4f23c758be40" width="49%"/>
    <img alt="Activation du service RDP" src="https://github.com/user-attachments/assets/b499739b-01b7-4f87-91f5-4abed04a77c1" width="49%"/> <img alt="Règle de pare-feu pour le RDP" src="https://github.com/user-attachments/assets/877beea0-9482-43c1-9eef-74712c004505" width="49%"/>

## Sources

* [Proxmox VE Wiki: Windows 2025 guest best practices](https://pve.proxmox.com/wiki/Windows_2025_guest_best_practices)
