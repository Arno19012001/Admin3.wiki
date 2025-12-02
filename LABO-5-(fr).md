# **Documentation du Labo 5 - Groupe 27**

## **Infrastructure**

### **1. Introduction et Objectif**

Ce document décrit l'évolution de notre infrastructure Active Directory. Après avoir déployé un premier Contrôleur de Domaine (DC), l'objectif est désormais de monitoter notre cluster de serveur proxmox.

À ce stade, notre infrastructure a été complétée par un **serveur de monitoring (`nmss2701`)** hébergeant l'application **LibreNMS** via Docker. Ce serveur a pour rôle de superviser activement la santé et les performances de nos deux hyperviseurs Proxmox (`hyps2701` et `hyps2702`) en utilisant le protocole SNMP.

### **2. Schéma Réseau**

### **3. Plan d'Adressage IP**

| Réseau (Nom logique) | Description | Adresse Réseau / CIDR | Adresses Statiques Notables |
| :--- | :--- | :--- | :--- |
| **VLAN 270 (`vmNet.270`)** | Réseau principal pour nos machines virtuelles. | `10.27.0.0/24` | `10.27.0.254` (Passerelle pfSense) <br> **`10.27.0.250` (Serveur LibreNMS)** |
| *... (le reste du tableau ne change pas) ...* | | | |

---

## **Documentation des Procédures du Labo 5**

### **Partie 4 : Déploiement du Serveur de Monitoring LibreNMS**

L'objectif de cette partie est d'installer et de configurer l'application LibreNMS en utilisant Docker pour superviser notre cluster Proxmox.

#### **A. Préparation du Serveur Hôte Docker (`nmss2701`)**

1. **Création de la VM** : Nous avons créé une nouvelle VM Debian 12 nommée `nmss2701` sur notre cluster.
    * **Réseau** : Connectée sur le `vmNet` avec le **VLAN Tag 270**.
    * **IP Fixe** : Nous lui avons assigné l'IP statique `10.27.0.250/24` directement dans sa configuration réseau.
    * **Passerelle** : `10.27.0.254`.
2. **Installation des pré-requis** : Nous avons mis à jour le système et installé les paquets nécessaires à Docker.

*Capture d'écran de la configuration de la VM et du test de connectivité.*
<img alt="installation_lnms_01" src="https://github.com/user-attachments/assets/d109d236-3946-4d42-a1bb-2fa2fa32a72b" />
<img alt="installation_lnms_02" src="https://github.com/user-attachments/assets/152b4388-a781-4f3e-a882-927cc4d90c53" />

#### **B. Installation de l'Environnement Docker**

Les commandes suivantes ont été exécutées sur `nmss2701` pour installer Docker Engine et Docker Compose.

```bash
# 1. Mettre à jour et installer les dépendances
sudo apt update && sudo apt upgrade -y
sudo apt install -y ca-certificates curl gnupg

# 2. Ajouter la clé GPG et le dépôt officiels de Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 3. Installer Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 4. Ajouter l'utilisateur courant au groupe 'docker' (nécessite une déconnexion/reconnexion)
sudo usermod -aG docker $USER
```