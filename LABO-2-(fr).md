# **Documentation du labo 2 - Groupe 27**

Avant de détailler les procédures, mettons à jour la description de notre infrastructure pour refléter les changements majeurs de ce laboratoire.

## Infrastructure

### **1. Introduction et Objectif**

Ce document décrit l'état actuel de notre infrastructure de laboratoire. L'objectif de ce projet est de construire une infrastructure serveur complète, segmentée et gérable, en partant des briques de base du réseau jusqu'au déploiement de services applicatifs.

À ce stade, notre infrastructure a évolué d'un simple hyperviseur isolé à un **cluster Proxmox à deux nœuds (`hyps2701` et `hyps2702`)**. Nous avons également mis en place les fondations d'un **réseau de stockage (SAN)** et d'un réseau de migration, permettant la haute disponibilité et la répartition de charge pour nos machines virtuelles.

### **2. Schéma Réseau**

**(Votre schéma existant doit être mis à jour pour inclure `hyps2702`, ainsi que les deux nouveaux réseaux dédiés : le réseau SAN et le réseau de Migration, qui relient les deux hyperviseurs. Le stockage iSCSI doit apparaître comme une entité externe connectée via le réseau SAN.)**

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

### **b) Hyperviseur : `hyps2701` et `hyps2702` (maintenant en cluster)**

* **Système** : Proxmox Virtual Environment
* **Cluster** : Les deux nœuds forment le cluster `cluster-27`, permettant une gestion centralisée et la migration des VMs.
* **Configuration Réseau (identique sur les deux, IPs exceptées)** :
  * **Interface de Management (`vmbr0`)** : `172.31.80.27` pour `hyps2701` et `172.31.80.127` pour `hyps2702`.
  * **Bridge VMs (`vmnets`)** : Bridge "VLAN aware" pour le trafic des VMs.
  * **Bridge SAN (`san`)** : Bridge dédié au stockage, avec un **MTU de 9000**.
  * **Bridge Migration (`migration`)** : Bridge dédié à la migration des VMs.
* **Configuration du Stockage** :
  * **Stockage ZFS local (`zfs-data`)** : Chaque nœud conserve son stockage local redondant.
  * **Stockage Partagé (`lvm-san-27`)** : Un nouveau stockage de type **LVM partagé** est maintenant disponible sur les deux nœuds. Il est basé sur une cible iSCSI et est destiné à héberger les disques des VMs qui nécessitent de la haute disponibilité.

---