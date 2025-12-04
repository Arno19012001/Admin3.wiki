# **Documentation du Labo 5 - Groupe 27**

## **Infrastructure**

### **1. Introduction et Objectif**

Ce document décrit l'évolution de notre infrastructure Active Directory. Après avoir déployé un premier Contrôleur de Domaine (DC), l'objectif est désormais de monitoter notre cluster de serveur proxmox.

À ce stade, notre infrastructure a été complétée par un **serveur de monitoring (`nmss2701`)** hébergeant l'application **LibreNMS** via Docker. Ce serveur a pour rôle de superviser activement la santé et les performances de nos deux hyperviseurs Proxmox (`hyps2701` et `hyps2702`) en utilisant le protocole SNMP.

### **2. Schéma Réseau**

![labo_05](https://github.com/user-attachments/assets/26b7cc6c-2f5a-49e7-a667-eeb2e7409957)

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

#### **C. Déploiement et Validation de LibreNMS**

1. **Préparation des fichiers de configuration** :

    ```bash
    # Cloner le projet officiel et se placer dans le bon dossier
    git clone https://github.com/librenms/docker.git
    cd docker/examples/compose/

    # Créer le fichier .env et le modifier
    nano .env
    ```

    *Contenu minimal configuré dans `.env` :*

    ```ini
    TZ=Europe/Brussels
    MYSQL_PASSWORD=VotreMotDePasseSolide
    DB_PASSWORD=VotreMotDePasseSolide
    LNMS_PASS=VotreMotDePasseAdmin
    SNMP_COMMUNITY=public
    ```

2. **Lancement de l'application** :

    ```bash
    docker compose up -d
    ```

3. **Finalisation de l'installation** (après avoir attendu 1-2 minutes) :

    ```bash
    # Créer le schéma de la base de données
    docker compose exec --user librenms librenms php /opt/librenms/lnms migrate --force

    # Valider l'installation
    docker compose exec --user librenms librenms php validate.php
    ```

### **Partie 5 : Configuration des Hôtes Proxmox pour le Monitoring**

#### **A. Mise à Jour des Dépôts Proxmox**

Pour pouvoir installer des paquets, nous avons d'abord dû configurer nos deux hyperviseurs (`hyps2701` et `hyps2702`) pour qu'ils utilisent les dépôts publics gratuits.

1. **Désactivation des dépôts "Enterprise"** : Nous avons commenté le contenu des fichiers `/etc/apt/sources.list.d/pve-enterprise.sources` et `/etc/apt/sources.list.d/ceph.sources`.
2. **Ajout des dépôts "No-Subscription"** : Nous avons créé de nouveaux fichiers de configuration (`proxmox.sources`, `ceph-public.sources`) pointant vers `http://download.proxmox.com` avec les composants `pve-no-subscription` et `no-subscription`.
3. **Mise à niveau complète** : Nous avons ensuite mis à jour et mis à niveau les deux serveurs.

    ```bash
    apt clean
    apt update
    apt dist-upgrade -y
    apt autoremove -y
    reboot
    ```

#### **B. Installation et Configuration de l'Agent SNMP**

Sur chaque hyperviseur Proxmox, nous avons installé et configuré l'agent SNMP pour qu'il réponde à notre serveur LibreNMS.

```bash
# 1. Installer le service
apt install snmpd -y

# 2. Configurer le service
nano /etc/snmp/snmpd.conf
```

*Contenu du fichier `snmpd.conf` :*

```conf
rocommunity public 10.27.0.250
sysLocation "EPHEC - Labo Reseaux"
sysContact  c.vier@students.ephec.be
```

```bash
# 3. Redémarrer et vérifier le service
systemctl restart snmpd
systemctl status snmpd
```

#### **C. Ajout des Hyperviseurs dans LibreNMS**

Depuis l'interface web de LibreNMS (`http://10.27.0.250:8000`), nous avons ajouté nos deux hyperviseurs via le menu `Devices > Add Device`, en spécifiant leur IP de management (`172.31.80.27` et `172.31.80.127`) et la communauté SNMP `public`.

<img alt="image" src="https://github.com/user-attachments/assets/9cf9ea48-f492-4b85-8707-b6f16d7b45bb" />

---

## **Synthèse Théorique sur SNMP (Insight)**

Cette section a pour but de démontrer notre compréhension personnelle des concepts fondamentaux du protocole SNMP.

### **1. OID et MIB : Le Dictionnaire de l'Appareil**

La MIB (Management Information Base) est une base de données virtuelles qui stocke la structure des informations de gestion d'une entité réseau de manière standardisée. Elle ne contient pas les valeurs mais bien la définition, le type, la description, leur niveau d'accès, etc, des variables. Une MIB a une arborescence en arbre allant de ISO à la variable recherchée.

Un OID (Object IDentification) est l'addresse unique d'une variable de l'entité réseau dans les MIBs. Concrètement, c'est une suite de nombres séparés par des points, exemple : `1.3.6.1.2.1.1.5.0` → nom de l’équipement (sysName). Il existe des OIDs standard (qui sont les mêmes pour tout le monde) et des OIDs propriétaires (qui sont spécifique à un constructeur). Un OID peut représenter un objet unique lorsqu'il se fini par `.0` (OID dit "de base") ou une ligne de table (OID dit "d'instance"), exemple : `ifInOctets.5` = octets reçus sur l’interface numéro 5 → OID complet = `1.3.6.1.2.1.2.2.1.10.5`.

Le serveur de supervision (LibreNMS) stocke les MIBs dont il a besoin pour traduire les OIDs en noms lisibles. Il transmet les OIDs sur lesquels il veut faire une action (`Get`/`GetNext`/`Set`/`Trap`) à l'agent SNMP qui lui stocke les valeurs des variables.

### **2. Communauté et Authentification : La Sécurité de SNMP**

En `SNMPv1`/`SNMPv2c`, il n'y a pas de réelle authentification, c'est-à-dire, il n'y a pas d'utilisateur avec mot de passe. Le seul mécanisme est la "Community string". C'est une chaine de caractères qui est partagée entre le manager et l'agent. Le manager envoie une requête à un agent avec sa community string **en clair**, l'agent la reçoit et vérifie si la community string est présente dans sa configuration. Si elle la reconnait, elle traite la requête, sinon elle l'ignore.

### **3. Avantages de SNMPv3**

Le premier avantage est que SNMPv3 est la mise en place d'utilisateurs uniques avec un système de mot de passe. Cela permet de mettre en place une preuve d'identité grâce au hash du mot de passe qui est envoyé avec la requête. Cela permet également d'avoir une granularité dans les permissions.

Le deuxième avantage est l'intégrité des données. Chaque requête est signée ce qui contre les attaque "man-in-the-middle".

Le troisième avantage est le chiffrement des données. Toutes les requêtes sont chiffrées et donc illisibles par un attaquant qui réussi à les intercepter.

### **4. SNMP Traps : Le Monitoring Actif vs Passif**

Un SNMP Traps est un concept de communication asynchrone entre l'agent (qui l'initie) et le manager. L'agent va envoyer des données au manager en fonction d'évènements sur l'entité réseau. Cela permet par exemple d'être notifié instantanément lorsqu'une entité réseau tombe ou a un erreur critique.

### **5. Analyse de Trame avec Wireshark**

* **Capture 1 : Une requête `GetRequest` de LibreNMS vers un Proxmox.**

    *Dans cette capture d'écran l'on peut voir que le manager LibreNMS (`10.27.0.250`) envoie un `GetRequest` à l'`hyps2701` (`172.31.80.27`). Il demande la valeur pour l'OID `1.3.6.1.2.1.1.2.0` qui correspond au `sysObjectID` qui représente le type et le constructeur du logiciel SNMP que l'agent utilise.*
    <img alt="capture 1" src="https://github.com/user-attachments/assets/2615de28-5128-481d-b930-6f5becab829b" />

    > [!NOTE]
    > On peut voir que ici on utilise SNMPv2c et que le community string est visible en clair. Il a comme valeur 'public'.

* **Capture 2 : La `GetResponse` correspondante du Proxmox vers LibreNMS.**

    *Dans cette capture d'écran c'est la réponse à la requête précédente que l'on peut voir. L'hyperviseur envoie un `GetResponse` au manager avec pour valeur un autre OID `1.3.6.1.4.1.8072.3.2.10` qui est traduit par `linux OBJECT IDENTIFIER ::= { netSnmpAgentOIDs 10 }` et qui correspond à un agent NET-SNMP standard pour Linux.*
    <img alt="capture 2" src="https://github.com/user-attachments/assets/45cec148-4c40-4520-bb5c-8ed86e364676" />

---

### **Bibliographie et Références**

* <https://pve.proxmox.com/wiki/Package_Repositories>
