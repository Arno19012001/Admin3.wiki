### Installation d'un linux docker server sur proxmox

Créer une vm debian 13 `nmss2701` sur le vlan 270 son ip fixe sera `10.27.0.250`.

<img width="1920" height="1080" alt="installation_lnms_01" src="https://github.com/user-attachments/assets/d109d236-3946-4d42-a1bb-2fa2fa32a72b" />

Une fois la vm installé, configurer l'ip pour qu'elle soit fixe et tester la connexion à internet.

<img width="1920" height="1080" alt="installation_lnms_02" src="https://github.com/user-attachments/assets/152b4388-a781-4f3e-a882-927cc4d90c53" />

## **Résumé des Commandes pour l'Installation de LibreNMS avec Docker**

Voici la séquence de commandes à exécuter sur une machine virtuelle Debian 12 fraîchement installée pour déployer LibreNMS.

### **Partie 1 : Installation de l'Environnement Docker**

Ces commandes préparent le serveur pour qu'il puisse exécuter des conteneurs.

```bash
# 1. Mettre à jour le système
sudo apt update && sudo apt upgrade -y

# 2. Installer les pré-requis pour ajouter le dépôt Docker
sudo apt install -y ca-certificates curl gnupg

# 3. Ajouter la clé GPG officielle de Docker (pour la sécurité)
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 4. Ajouter le dépôt Docker aux sources du système
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 5. Installer Docker Engine et Docker Compose
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 6. (TRÈS IMPORTANT) Ajouter son utilisateur au groupe docker pour ne plus avoir à utiliser 'sudo'
sudo usermod -aG docker $USER

# ==> À ce stade, il faut se DÉCONNECTER et se RECONNECTER à la session SSH.

# 7. Vérifier que l'installation a réussi (sans sudo)
docker --version
docker compose version
```

### **Partie 2 : Déploiement de l'Application LibreNMS**

Ces commandes téléchargent et lancent l'application LibreNMS.

```bash
# 1. Cloner le projet officiel depuis GitHub
git clone https://github.com/librenms/docker.git

# 2. Se placer dans le dossier de l'exemple Docker Compose
cd docker/examples/compose/

# 3. Créer le fichier de variable d'env
nano .env

# Éditer le fichier de configuration
# Dans ce fichier, il faut configurer au minimum :
#TZ=Europe/Brussels
#MYSQL_DATABASE=librenms
#MYSQL_USER=librenms
#MYSQL_PASSWORD=MonMotDePasseSolide123!
#LNMS_PASS=MotDePassePourLInterfaceWeb
#SNMP_COMMUNITY=public
#PUID=1000
#PGID=1000

# 5. Lancer tous les conteneurs en arrière-plan
docker compose up -d
```

### **Partie 3 : Finalisation et Validation de l'Installation**

Ces commandes permettent de s'assurer que la base de données est correctement initialisée et que l'application est saine.

```bash
# 1. (Attendre 1 à 2 minutes) Créer le schéma de la base de données (les tables)
#    La commande est exécutée en tant qu'utilisateur 'librenms' pour des raisons de sécurité.
docker compose exec --user librenms librenms php /opt/librenms/lnms migrate --force

# 2. Lancer le script de validation pour vérifier la santé de l'installation
docker compose exec --user librenms librenms php validate.php

# ==> Si tout est OK, l'application est accessible via http://<IP_DU_SERVEUR>:8000
```

### **Commandes de Gestion Utiles (En cas de problème)**

Ces commandes ont été cruciales pendant notre débogage.

```bash
# Pour voir l'état de tous les conteneurs
docker compose ps

# Pour voir les logs d'un conteneur spécifique (ex: librenms)
docker compose logs librenms

# Pour arrêter et supprimer proprement tous les conteneurs de l'application
docker compose down

# (LA PLUS IMPORTANTE POUR RÉINITIALISER)
# Pour arrêter, supprimer les conteneurs ET supprimer les volumes de données (comme la BDD)
docker compose down -v
```

### Passage à la version gratuite de proxmox

**Objectif :** Mettre à jour le serveur et installer l'agent de monitoring SNMP.

**Pré-requis :** Connecte-toi en SSH sur `hyps2701`.

#### **Étape 1 : Corriger les Dépôts Proxmox**

On applique directement la solution trouvée pour éviter les erreurs de connexion.

```bash
# 1. Modifier le dépôt Proxmox pour utiliser la version gratuite (no-subscription) en HTTP
#    pour éviter les erreurs 401 et les erreurs SSL.
nano /etc/apt/sources.list.d/pve-enterprise.sources

# ==> Dans ce fichier, commente toutes les lignes

# 2. Désactiver le dépôt payant de Ceph.
nano /etc/apt/sources.list.d/ceph.sources

# ==> Dans ce fichier, commente toutes les lignes

# 3. Ajouter le dépot gratuit de proxmox
nano /etc/apt/sources.list.d/proxmox.sources
```

Voici le contenu à ajouter dans `proxmox.sources`

```sources
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

Enfin ajoute ces lignes dans `/etc/apt/sources.list.d/ceph.sources`

```sources
Types: deb
URIs: http://download.proxmox.com/debian/ceph-squid
Suites: trixie
Components: no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

#### **Étape 2 : Nettoyer, Mettre à Jour et Mettre à Niveau le Système**

On fait de la place avant de commencer, puis on lance la mise à jour complète.

```bash
# 1. Vider le cache apt pour libérer de l'espace disque (prévention de l'erreur "No space left")
apt clean

# 2. Mettre à jour la liste des paquets depuis les nouveaux dépôts
apt update

# 3. Lancer la mise à niveau complète du système
apt dist-upgrade -y

# 4. Nettoyer les anciens paquets qui ne sont plus nécessaires
apt autoremove -y
```

#### **Étape 3 : Redémarrer le Serveur**

C'est indispensable pour appliquer la mise à jour du noyau.

```bash
# Important : Assure-toi qu'aucune VM ne tourne sur hyps2701 avant de lancer cette commande.
reboot
```

### Connexion des proxmox au service librenms via snmp


#### **Étape 4 : Installer et Configurer l'Agent SNMP**

Une fois le serveur redémarré, reconnecte-toi en SSH.

```bash
# 1. Installer le service SNMP
apt install snmpd -y

# 2. Remplacer la configuration par défaut par notre configuration sécurisée
nano /etc/snmp/snmpd.conf

# ==> Supprime tout le contenu du fichier et colle uniquement ces trois lignes :
# rocommunity public 10.27.0.250
# sysLocation "EPHEC - Labo Reseaux"
# sysContact  c.vier@students.ephec.be

# 3. Redémarrer le service SNMP pour appliquer les changements
systemctl restart snmpd

# 4. Vérifier que le service fonctionne correctement
systemctl status snmpd
# ==> Tu dois voir "active (running)" en vert. Appuie sur 'q' pour quitter.
```

### Ajouter les hyp dans l'interface librenms

Cliquer sur Devices > Add devices puis ajouter les infos de nos hyp 

* IP : 172.31.80.(1)27
* Community : public

### Ressources

https://pve.proxmox.com/wiki/Package_Repositories