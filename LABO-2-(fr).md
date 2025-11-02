# **Documentation du labo 2 - Groupe 27**

**Auteurs:** Arno Stärkel et Clément Vier

**Date de rédaction:** 30/10/2025

Avant de détailler les procédures, mettons à jour la description de notre infrastructure pour refléter les changements majeurs de ce laboratoire.

## Infrastructure

### **1. Introduction et Objectif**

Ce document décrit l'état actuel de notre infrastructure de laboratoire. L'objectif de ce projet est de construire une infrastructure serveur complète, segmentée et gérable, en partant des briques de base du réseau jusqu'au déploiement de services applicatifs.

À ce stade, notre infrastructure a évolué d'un simple hyperviseur isolé à un **cluster Proxmox à deux nœuds (`hyps2701` et `hyps2702`)**. Nous avons également mis en place les fondations d'un **réseau de stockage (SAN)** et d'un réseau de migration, permettant la haute disponibilité et la répartition de charge pour nos machines virtuelles.

### **2. Schéma Réseau**

![labo02](https://github.com/user-attachments/assets/bb86b08e-b966-4efa-ae26-8f0c65205450)

### **3. Plan d'Adressage IP**

Le plan d'adressage s'est étendu pour inclure notre second hyperviseur et les réseaux spécialisés.

| Réseau (Nom logique) | Description | Adresse Réseau / CIDR | Adresses Statiques Notables |
| :--- | :--- | :--- | :--- |
| **Management (`stuMgm`)** | Réseau d'administration de nos équipements. | `172.31.80.0/24` | `172.31.80.27` (hyps2701) <br> `172.31.80.127` (hyps2702) <br> `172.31.80.227` (pfSense) |
| **Stockage (`stuSan`)** | Réseau dédié au trafic de stockage iSCSI. | `10.250.0.0/24` | `10.250.0.27` (hyps2701) <br> `10.250.0.127` (hyps2702) |
| **Migration (`stuMig`)** | Réseau dédié à la migration des VMs. | `10.250.1.0/24` | `10.250.1.27` (hyps2701) <br> `10.250.1.127` (hyps2702) |
| **VMs - VLAN 270 (`LAN_VMs`)** | Réseau principal pour nos machines virtuelles. | `10.27.0.0/24` | `10.27.0.254` (Passerelle pfSense) |
| **WAN (`stuWan`)** | Segment réseau pour l'accès externe. | `172.31.90.0/24` | `172.31.90.27` (Interface WAN de pfSense) |

### **4. Description des Composants Actifs**

**Les hyperviseur : `hyps2701` et `hyps2702` sont maintenant en cluster**

* **Système** : Proxmox Virtual Environment
* **Cluster** : Les deux nœuds forment le cluster `cluster-27`, permettant une gestion centralisée et la migration des VMs.
* **Configuration Réseau (identique sur les deux, IPs exceptées)** :
  * **Interface de Management (`vmbr0`)** : `172.31.80.27` pour `hyps2701` et `172.31.80.127` pour `hyps2702`.
  * **Bridge VMs (`vmNet`)** : Bridge "VLAN aware" pour le trafic des VMs.
  * **Bridge SAN (`san`)** : Bridge dédié au stockage, avec un **MTU de 9000**.
  * **Bridge Migration (`mig`)** : Bridge dédié à la migration des VMs.
* **Configuration du Stockage** :
  * **Stockage ZFS local (`zfs-data`)** : Chaque nœud conserve son stockage local redondant.
  * **Stockage Partagé (`lvm-san-27`)** : Un nouveau stockage de type **LVM partagé** est maintenant disponible sur les deux nœuds. Il est basé sur une cible iSCSI et est destiné à héberger les disques des VMs qui nécessitent de la haute disponibilité.

---

## **Documentation des Procédures du Labo 2**

### **Partie 3 : Mise en place du Cluster Proxmox et du SAN**

L'objectif de cette partie est de faire évoluer notre infrastructure d'un hyperviseur unique vers un cluster à deux nœuds avec un stockage partagé, posant ainsi les bases de la haute disponibilité.

#### **A. Pré-requis : Déploiement du second hyperviseur (`hyps2702`)**

1. **Installation de Proxmox** : Nous avons déployé un second serveur Proxmox (`hyps2702`) en suivant la même procédure que pour le premier (Labo 1).
    * **Attention** : La seule différence majeure lors de l'installation est l'adressage réseau :
        * **Hostname (FQDN)** : `hyps2702.lab.ephec-ti.be`
        * **IP Address** : `172.31.80.127/24` (nous ajoutons 100 au dernier octet de l'IP du premier hyperviseur).
        * **Gateway** et **DNS Server** restent `172.31.80.254`.

<img alt="Capture d’écran du 2025-10-30 16-38-12" src="https://github.com/user-attachments/assets/c425ad65-0958-4817-b790-c7f579e6904a" />

<img alt="Capture d’écran du 2025-10-30 16-38-22" src="https://github.com/user-attachments/assets/cc71e1b3-e9d6-4c75-9627-5436fe6713c2" />

2. **Création d'une seconde VM** : Pour les tests de validation, nous avons créé une seconde machine virtuelle Debian (`deb02`) sur notre premier hyperviseur.

#### **B. Préparation des Réseaux sur les deux Hyperviseurs**

Avant de créer le cluster, nous devons préparer les réseaux spécialisés sur **chacun de nos deux hyperviseurs** (`hyps2701` et `hyps2702`).

1. **Tableau de correspondance des interfaces** : Pour éviter les erreurs, nous avons d'abord listé les interfaces de chaque serveur.

    | Hyperviseur | Nom Linux | MAC Address | Réseau Logique (Bridge Parent) | Bridge Proxmox Associé |
    | :--- | :--- | :--- | :--- | :--- |
    | **`hyps2701`** | `ens18` | `BC:24:11:44:BC:D7` | `stuMgm` | `vmbr0` |
    | **`hyps2701`** | `ens19` | `BC:24:11:03:B0:52` | `stuVmNet` | `vmNet` |
    | **`hyps2701`** | `ens20` | `BC:24:11:25:78:B8` | `stuMig` | `mig` |
    | **`hyps2701`** | `ens21` | `BC:24:11:54:C3:01` | `stuSan` | `san` |
    | **`hyps2702`** | `ens18` | `BC:24:11:1F:A2:B3` | `stuMgm` | `vmbr0` |
    | **`hyps2702`** | `ens19` | `BC:24:11:76:84:C8` | `stuVmNet` | `vmNet` |
    | **`hyps2702`** | `ens20` | `BC:24:11:B8:AA:F3` | `stuMig` | `mig` |
    | **`hyps2702`** | `ens21` | `BC:24:11:0B:71:05` | `stuSan` | `san` |

2. **Création des Linux Bridges** : Dans l'interface web de chaque Proxmox (`System > Network`), nous avons créé les bridges suivants :
    * **Bridge `san`** :
        * **IP/CIDR** : `10.250.0.27/24` (sur hyps2701) et `10.250.0.127/24` (sur hyps2702).
        * **Bridge ports** : L'interface physique connectée au réseau `stuSan`.
        * **MTU** : **`9000`** (Très important pour optimiser le trafic de stockage iSCSI).
    * **Bridge `mig`** :
        * **IP/CIDR** : `10.250.1.27/24` (sur hyps2701) et `10.250.1.127/24` (sur hyps2702).
        * **Bridge ports** : L'interface physique connectée au réseau `stuMig`.
    * **Bridge `vmNet`** : Nous avons vérifié que ce bridge, créé au labo 1, existait bien sur les deux nœuds, sans IP et avec l'option "VLAN aware" cochée.

<img alt="Capture d’écran du 2025-10-30 17-12-39" src="https://github.com/user-attachments/assets/56ab9306-1515-49be-a214-b863cd8218d5" />

<img alt="Capture d’écran du 2025-10-30 17-14-51" src="https://github.com/user-attachments/assets/5d1cd818-09f7-4f90-87a0-973b839f6b24" />

3. **Application** : Après chaque configuration réseau, nous avons cliqué sur **`Apply Configuration`**.

#### **C. Création du Cluster Proxmox**

1. **Créer le Cluster (sur `hyps2701`)** :
    * Nous nous sommes connectés à `hyps2701`.
    * Dans `Datacenter > Cluster`, nous avons cliqué sur `Create Cluster`.
    * **Cluster Name** : `cluster-27`.
    * **Cluster Network** : Nous avons sélectionné le réseau de migration (`10.250.1.27/24`).

<img alt="Capture d’écran du 2025-10-30 17-16-06" src="https://github.com/user-attachments/assets/96eb763a-4323-4d84-b725-942f62a9a203" />

<img alt="Capture d’écran du 2025-10-30 17-16-37" src="https://github.com/user-attachments/assets/540a81c8-0de4-41ed-9d99-2e50840d4508" />

2. **Joindre le Cluster (depuis `hyps2702`)** :
    * Sur `hyps2701`, nous sommes allés dans `Datacenter > Cluster` et nous avons cliqué sur `Join Information` pour copier les informations de connexion.
    * Nous nous sommes ensuite connectés à `hyps2702`.
    * Dans `Datacenter > Cluster`, nous avons cliqué sur `Join Cluster`, collé les informations, et entré le mot de passe root de `hyps2701`.

<img alt="Capture d’écran du 2025-10-30 17-17-18" src="https://github.com/user-attachments/assets/528a27b7-1410-4e54-a97a-c1c2df3b773c" />

<img alt="Capture d’écran du 2025-10-30 17-18-04" src="https://github.com/user-attachments/assets/53139409-19c3-4575-a89a-63e468f3041c" />

<img alt="Capture d’écran du 2025-10-30 17-19-26" src="https://github.com/user-attachments/assets/5066f9d6-9c10-486e-9c24-b7c3d935dcce" />

Après quelques instants, les deux serveurs sont apparus sous le même `Datacenter` dans l'interface web, confirmant le succès de l'opération.

<img alt="Capture d’écran du 2025-10-30 17-23-40" src="https://github.com/user-attachments/assets/5922f129-9d4b-4577-b963-33dc71ee593d" />

#### **D. Configuration du Stockage Partagé (SAN)**

1. **Ajout de la Cible iSCSI** :
    * Dans `Datacenter > Storage`, nous avons cliqué sur `Add > iSCSI`.
    * **ID** : `san-iscsi-27`.
    * **Portal** : `10.250.0.201` (l'IP du serveur de stockage iSCSI, dépendant de l'hyperviseur physique sur lequel nos VMs tournent).
    * **Target** : L'outil a scanné et nous avons sélectionné la cible correspondant à notre groupe 27.

<img alt="Capture d’écran du 2025-10-30 17-30-45" src="https://github.com/user-attachments/assets/5c01fc97-8433-4467-a118-7b76007f68d0" />

2. **Création du Volume LVM Partagé** :
    * Dans `Datacenter > Storage`, nous avons cliqué sur `Add > LVM`.
    * **ID** : `lvm-san-27`.
    * **Base storage** : Nous avons sélectionné le stockage iSCSI que nous venions d'ajouter (`san-iscsi-27`).
    * **Volume Group** : Nous avons sélectionné le volume correspondant à notre groupe.
    * **Shared** : **Nous avons coché cette case cruciale** pour que le stockage soit accessible par les deux nœuds.

<img alt="Capture d’écran du 2025-10-30 17-32-39" src="https://github.com/user-attachments/assets/f5a81f3b-df13-467f-995f-60d429795e31" />

#### **E. Validation**

La configuration est terminée, il est temps de la valider.

1. **Migration d'une VM** :
    * Sur `hyps2701`, nous avons fait un clic droit sur notre VM `Deb02` et choisi `Migrate`.
    * **Target node** : `hyps2702`.
    * **Target storage** : **`lvm-san-27`**.
    * La migration "à froid" (la VM était éteinte) a déplacé la VM et son disque sur le nouveau nœud et le nouveau stockage.

<img alt="image" src="https://github.com/user-attachments/assets/f7f5b8dc-57ee-4f06-8c62-4a92d0ed233f" />

<img alt="image" src="https://github.com/user-attachments/assets/7504b929-7031-4661-a54e-1883236f58d4" />

<img alt="image" src="https://github.com/user-attachments/assets/e608c371-1bfe-4b21-84e9-1ee2f3ac58df" />

2. **Test de Connectivité** :
    * Nous avons démarré nos deux VMs (`Deb01` sur `hyps2701` et `Deb02` sur `hyps2702`).
    * Nous avons vérifié qu'elles obtenaient bien une IP de notre pfSense.
    * Depuis la console de `Deb01`, nous avons lancé un `ping` vers l'IP de `Deb02`. Le ping a fonctionné, validant que la communication réseau est maintenue même lorsque les VMs sont sur des hyperviseurs différents.

<img alt="image" src="https://github.com/user-attachments/assets/920ec95f-8654-4439-a0e8-2ede62634851" />

<img alt="image" src="https://github.com/user-attachments/assets/073c9631-2323-4a22-968e-1c86f20f0619" />

Notre cluster est maintenant pleinement fonctionnel, avec un stockage partagé permettant la migration des machines virtuelles.
