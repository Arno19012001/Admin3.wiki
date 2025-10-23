# **Documentation du labo 1 - Groupe 27**

**Auteurs** : Arno & Clément

**Date** : 23 octobre 2025

## **Infrastructure**

### **0. Schéma**

![labo1](https://github.com/user-attachments/assets/0794c907-c799-433c-a283-72a542a5a23b)

### **1. Introduction et Objectif**

Ce document décrit l'état actuel de notre infrastructure de laboratoire. L'objectif de ce projet est de construire une infrastructure serveur complète, segmentée et gérable, en partant des briques de base du réseau jusqu'au déploiement de services applicatifs.

À ce stade, nous avons mis en place la fondation de notre réseau avec un pare-feu pfSense et notre premier hyperviseur Proxmox. L'infrastructure est prête à accueillir ses premières machines virtuelles.

### **2. Architecture et Schéma Réseau**

Notre infrastructure est hébergée au sein de l'environnement de virtualisation de l'EPHEC. L'accès se fait via un serveur de rebond (Jump Server) qui nous donne une porte d'entrée sécurisée vers notre réseau de management.

Le cœur de notre réseau est notre pare-feu `fwns2701` (pfSense), qui route le trafic entre notre réseau WAN (accès externe), notre réseau de Management (pour administrer les équipements) et nos réseaux de VMs.

Notre hyperviseur `hyps2701` (Proxmox) est connecté à la fois au réseau de management pour son administration et à un réseau dédié aux VMs.

**(Nous allons insérer ici un schéma réalisé avec un outil comme `draw.io` ou `Lucidchart` pour visualiser les connexions décrites ci-dessous)**

### **3. Plan d'Adressage IP**

| Réseau (Nom logique) | Description | Adresse Réseau / CIDR | Passerelle par Défaut | Adresses Statiques Notables |
| :--- | :--- | :--- | :--- | :--- |
| **WAN (`stuWan`)** | Segment réseau pour l'accès externe. | `172.31.90.0/24` | `172.31.90.254` | `172.31.90.27` (Interface WAN de pfSense) |
| **Management (`stuMgm`)** | Réseau d'administration de nos équipements. | `172.31.80.0/24` | `172.31.80.254` | `172.31.80.227` (Interface MGM de pfSense) <br> `172.31.80.27` (Interface de Management de Proxmox) |
| **VMs - VLAN 270 (`LAN_VMs`)** | Réseau principal pour nos machines virtuelles. | `10.27.0.0/24` | `10.27.0.254` | `10.27.0.254` (Interface VLAN de pfSense) <br> `10.27.0.253` (IP de test sur Proxmox) |

### **4. Description des Composants Actifs**

#### **a) Pare-feu / Routeur : `fwns2701`**

* **Système** : pfSense Community Edition
* **Rôle** : C'est le routeur central de notre infrastructure. Il assure les fonctions de pare-feu, de passerelle par défaut pour nos réseaux internes, et de serveur DHCP pour le réseau des VMs.
* **Interfaces Réseau** :
  * **WAN (`vtnet0`)** : Connectée au `stuWan`, avec l'IP `172.31.90.27`. C'est notre porte de sortie vers l'extérieur.
  * **MGM (`vtnet1`)** : Connectée au `stuMgm`, avec l'IP `172.31.80.227`. C'est par cette interface que nous accédons à l'interface web de pfSense.
  * **VMNET (`vtnet2`)** : Connectée au `stuVmNet`. Cette interface physique sert de "tronc" pour nos VLANs.
  * **LAN_VMs (VLAN 270 sur `vtnet2`)** : Interface virtuelle pour notre réseau de VMs, avec l'IP `10.27.0.254`. Elle sert de passerelle pour toutes les VMs de ce réseau.
* **Services Actifs** :
  * **DHCP Server** : Activé sur l'interface `OPT2`, distribue des adresses dans la plage `10.27.0.50` à `10.27.0.100`.

#### **b) Hyperviseur : `hyps2701`**

* **Système** : Proxmox Virtual Environment
* **Rôle** : C'est notre serveur de virtualisation. Il hébergera toutes nos futures machines virtuelles (serveurs web, contrôleurs de domaine, etc.).
* **Configuration Réseau** :
  * **Interface de Management (`vmbr0`)** : Dispose de l'IP `172.31.80.27` sur le réseau de management, ce qui nous permet de l'administrer via l'interface web `https://172.31.80.27:8006`.
  * **Bridge VMs (`vmnets`)** : Un bridge Linux configuré en mode "VLAN aware" et connecté à l'interface physique qui est sur le réseau `stuVmNet`. Il agit comme un commutateur virtuel pour nos VMs.
* **Configuration du Stockage** :
  * **Pool ZFS (`zfs-data`)** : Un volume de stockage principal configuré en **miroir (RAID 1)** à partir de deux disques durs virtuels de 16Go. C'est ici que les disques de nos VMs seront stockés pour garantir la redondance.
  * **Stockage Local (`local`)** : Utilisé pour stocker les images ISO (comme celle de Debian que nous avons téléchargée) et les sauvegardes.

### **5. État Actuel et Validation**

L'infrastructure de base est actuellement **opérationnelle**. La communication entre notre hyperviseur Proxmox et notre pare-feu pfSense via le VLAN 270 a été **validée avec succès** par un test de ping.

Nous disposons d'une fondation réseau saine et d'un hyperviseur prêt à l'emploi avec un stockage redondant. La prochaine étape est le déploiement de notre première machine virtuelle sur ce socle.

## **Documentation**

### **Partie 1 : Déploiement et Configuration de notre Firewall pfSense (`fwns2701`)**

Pour cette première partie, notre objectif est de mettre en place le routeur principal de notre infrastructure. Il va gérer les accès externes et les différents réseaux que nous allons créer.

#### **A. Pré-requis et Connexion**

1. **Accès à l'environnement** : Pour commencer, nous nous sommes connectés en RDP depuis une machine de l'EPHEC au serveur de rebond de notre groupe (groupe 27). L'adresse que nous avons utilisée est `193.190.65.82:33896` (si ça ne marche pas, il faut utiliser l'adresse `193.190.65.82:33894`).
2. **Accès à Proxmox** : Une fois sur le jump server, nous avons ouvert un navigateur sur l'adresse `https://hyp-01.lab.ephec-ti.be`.
3. **Identification** : Nous nous sommes connectés avec nos identifiants :
    * Utilisateur : `stu27`
    * Mot de passe : `Test1234!` (Nous l'avons bien entendu changé par `********************`)

#### **B. Installation de pfSense (via la console Proxmox)**

1. **Démarrage** : Nous avons allumé notre machine virtuelle `fwns2701` via <https://hyp-01.lab.ephec-ti.be>.
2. **Identification des interfaces** : Nous avons vérifié l'onglet `Hardware` de la VM pour identifier les réseaux virtuels (`bridge`) connectés à chaque interface :
    * `net0` est sur `stuWan` (ce sera notre interface WAN).
    * `net1` est sur `stuMgm` (ce sera notre interface de Management).
    * `net2` est sur `stuVmNet` (ce sera le réseau pour nos futures VMs).
    
<img alt="image" src="https://github.com/user-attachments/assets/3ab4e883-b582-4d8a-9341-aec962512d69" />

3. **Lancement de l'installation** : Dans la console de la VM, nous avons suivi l'installeur :
    * Acceptation des conditions d'utilisation.
    * Choix de "Install".
    * Nous avons continué avec les options par défaut jusqu'à la fin.
4. **Redémarrage** : Une fois l'installation terminée, nous avons choisi `Reboot`.
#### **C. Configuration Initiale de pfSense (via la console)**

Après le redémarrage, nous avons configuré les interfaces depuis la console.

1. **Assignation des VLANs** : pfSense nous a demandé si nous voulions configurer des VLANs, nous avons répondu `n` (non).
2. **Assignation des Interfaces** : Nous les avons assignées comme suit :
    * Interface **WAN** : `vtnet0` (correspondant à `net0`).
    * Interface **LAN** : `vtnet1`.
    * Interface optionnelle **OPT1** : `vtnet2`.
    * Nous avons ensuite validé ce choix.
   
<img alt="Capture d'écran 2025-10-23 171917" src="https://github.com/user-attachments/assets/30607e02-32da-40c5-9ec7-9c8383b7b1d1" />

3. **Configuration des Adresses IP** :
    * Dans le menu principal, nous avons choisi l'option `2) Set interface(s) IP address`.
    * **Configuration de l'interface WAN (1)** :
        * Configure IPv4 address via DHCP? -> `n`
        * Enter the new WAN IPv4 address -> `172.31.90.27/24`
        * Enter the new WAN IPv4 upstream gateway address -> `172.31.90.254`
        * Configure IPv6? -> `n`
        * Enable DHCP server on WAN? -> `n`
    * **Configuration de l'interface LAN (2)** :
        * Configure IPv4 address via DHCP? -> `n`
        * Enter the new LAN IPv4 address -> `172.31.80.227/24`
        * Pour la Gateway, nous avons simplement appuyé sur `Entrée`.
        * Configure IPv6? -> `n`
        * Enable DHCP server on LAN? -> `n`
    
<img alt="image" src="https://github.com/user-attachments/assets/4605b5cb-936a-4b45-b374-b768c737e7f2" />

#### **D. Configuration Avancée de pfSense (via l'interface graphique)**

Nous nous sommes connectés à l'interface web via `http://172.31.80.227` depuis le jump server, avec les identifiants par défaut : `admin` / `pfsense`.

1. **Renommage des Interfaces** :
    * Dans `Interfaces > Assignments`, nous avons renommé `LAN` en `MGM` et `OPT1` en `VMNET` pour que ce soit plus clair pour nous.
    
<img alt="image" src="https://github.com/user-attachments/assets/25ff8c75-bf2e-415e-bf30-1dcf864027d7" />

2. **Création du VLAN pour nos VMs** :
    * Nous sommes allés dans `Interfaces > Assignments`, onglet `VLANs`, et nous avons cliqué sur `Add`.
    * Parent Interface : `VMNET`.
    * VLAN Tag : `270` (format `GID0` pour notre groupe 27).
    * Nous avons sauvegardé.
3. **Création et Activation de notre nouvelle interface "LAN des VMs"** :
    * De retour dans `Interfaces > Assignments`, nous avons ajouté le VLAN que nous venions de créer comme nouvelle interface (`OPT2`).
    * Nous avons cliqué sur `OPT2` pour la configurer :
        * Coché `Enable interface`.
        * Description : `OPT2`.
        * IPv4 Configuration Type : `Static IPv4`.
        * IPv4 Address : `10.27.0.254/24`.
        * Nous avons sauvegardé et appliqué les changements.
    
<img alt="image" src="https://github.com/user-attachments/assets/de7876a4-c9e3-4df6-a626-39d42efd5919" />

4. **Activation du DHCP pour nos VMs** :
    * Dans `Services > DHCP Server`, onglet `OPT2`, nous avons activé le service.
    * Nous avons défini une plage d'adresses de `10.27.0.50` à `10.27.0.100` et sauvegardé.
    * Dans `System > Advanced > Networking`, choisir `Kea DHCP` pour le `Serveur Backend`.
    
<img alt="image" src="https://github.com/user-attachments/assets/d880dafa-44b2-447a-a0b4-efae9ed46911" />

5. **Création de la Règle de Pare-feu** :
    * Dans `Firewall > Rules`, onglet `OPT2`, nous avons ajouté une règle `Pass` pour le protocole `Any` depuis n'importe quelle source vers n'importe quelle destination, afin de tout autoriser pour le moment.
    * Nous avons sauvegardé et appliqué.
    
<img alt="image" src="https://github.com/user-attachments/assets/f5719487-20ef-4963-b749-aa614f3df730" />

---

### **Partie 2 : Installation de notre Proxmox (`hyp2701`)**

Maintenant que notre routeur pfSense est prêt, nous allons passer à la deuxième grande étape : l'installation de notre propre hyperviseur Proxmox.

#### **A. Lancement et Installation**

1. Sur `hyp-01.lab.ephec-ti.be`, nous allons démarrer notre VM `hyp2701`.
2. Nous lancerons l'installation via la console en choisissant l'option graphique (`Install Proxmox VE (Graphical)`).
3. Lors du choix du disque, nous ferons bien attention à sélectionner le disque de 8Go.

#### **B. Configuration Réseau (pendant l'installation)**

C'est l'étape cruciale pour laquelle nous devrons être attentifs.

1. **Interface de Management** : Nous avons déjà identifié dans l'onglet `Hardware` de la VM la carte réseau connectée au `bridge` **`stuMgm`**. C'est celle que nous sélectionnerons.
2. **Paramètres IP** : Voici les informations que nous allons entrer :
    * **Hostname (FQDN)** : `hyps2701.lab.ephec-ti.be`
    * **IP Address** : `172.31.80.27/24`
    * **Gateway** : `172.31.80.254`
    * **DNS Server** : `172.31.80.254`

<img alt="Capture d’écran du 2025-10-23 15-59-01" src="https://github.com/user-attachments/assets/2b156f95-84c7-4fbb-b8ff-99a4fe2a4873" />

<img alt="Capture d’écran du 2025-10-23 15-59-16" src="https://github.com/user-attachments/assets/9ab73776-f217-47cb-bf8a-2feb8ca70788" />

#### **C. Première Connexion et Configuration de Proxmox**

Une fois l'installation terminée et la machine redémarrée, nous allons nous connecter à notre propre instance Proxmox pour la configurer.

1. **Accès à notre Proxmox** : Depuis le jump server, nous ouvrons un nouvel onglet dans le navigateur et nous nous connectons à l'adresse de management de notre hyperviseur : `https://172.31.80.27:8006`.
    * **Note de sécurité** : Le navigateur affichera un avertissement de sécurité car le certificat SSL est auto-signé. Nous cliquons sur "Avancé" puis "Continuer vers le site" pour accepter le risque.
2. **Identification** : Nous utilisons l'utilisateur `root` et le mot de passe que nous avons défini lors de l'installation.

<img alt="Capture d’écran du 2025-10-23 16-09-51" src="https://github.com/user-attachments/assets/12a6dde4-1dd8-4c7d-9db7-499951701757" />

#### **D. Configuration du Réseau pour les VMs**

Notre première tâche de configuration est de créer le réseau virtuel qui accueillera nos futures VMs. Ce réseau doit être capable de comprendre les VLANs pour communiquer avec notre pfSense.

1. **Navigation** : Dans le menu de gauche, nous sélectionnons notre serveur `hyps2701`, puis nous allons dans `System > Network`.
2. **Création du Linux Bridge** :
    * Nous cliquons sur `Create > Linux Bridge`.
    * Nous remplissons les champs comme suit :
        * **Name** : `vmnets`
        * **VLAN aware** : Nous cochons cette case. C'est l'option la plus importante, elle active la reconnaissance des tags VLAN.
        * **Bridge ports** : Nous entrons ici le nom de l'interface réseau physique connectée au réseau `stuVmNet`. Pour le savoir, nous pouvons vérifier dans l'onglet `Hardware` de notre VM `hyp2701` (sur l'hyperviseur principal `hyp-01`) à quelle interface (`net0`, `net1`, etc.) correspond ce réseau. Ce sera probablement `ens19` ou un nom similaire.
        * Nous laissons les champs IP et Gateway vides, car ce bridge ne sert que de commutateur virtuel.
    
<img alt="Capture d’écran du 2025-10-23 16-13-04" src="https://github.com/user-attachments/assets/4d65805d-ddc5-4052-96b2-6462039b6849" />

<img alt="Capture d’écran du 2025-10-23 16-17-56" src="https://github.com/user-attachments/assets/06347997-822b-4346-9b06-0415b318010d" />

3. **Application de la configuration** : Après avoir créé le bridge, une note en rouge apparaît en haut de la page. **Il est crucial de cliquer sur `Apply Configuration`** pour que les changements soient pris en compte.

#### **E. Configuration de notre Stockage**

Nous allons maintenant configurer notre espace de stockage pour les VMs en utilisant ZFS en miroir (RAID 1) pour assurer la redondance des données.

1. **Création du volume ZFS** :
    * Nous sélectionnons notre serveur `hyps2701`, puis nous allons dans `Disks > ZFS`.
    * Nous cliquons sur `Create: ZFS`.
    * Dans la nouvelle fenêtre :
        * **Name** : Nous le nommons `zfs-data` (ou un autre nom clair).
        * **RAID Level** : Nous choisissons `Mirror`.
        * **Disks** : Nous cochons les deux disques de 16G disponibles (ex: `/dev/vdb` et `/dev/vdc`).
    * Nous cliquons sur `Create`. Proxmox va préparer les disques et créer le pool ZFS.

<img alt="Capture d’écran du 2025-10-23 16-20-11" src="https://github.com/user-attachments/assets/fffb3070-d32c-4756-9736-02ccdd47c170" />

2. **Téléchargement de l'image ISO de Debian** :
    * Pour installer nos VMs, nous avons besoin d'une image d'installation. Nous allons la télécharger directement sur Proxmox.
    * Dans le menu de gauche, nous sélectionnons le stockage `local (hyps2701)`, puis `ISO Images`.
    * Nous cliquons sur `Download from URL`.
    * Nous collons l'URL de l'image Debian Netinstall : `https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.1.0-amd64-netinst.iso` (Note: la version peut changer, mais le lien reste similaire).
    * Nous cliquons sur `Query URL` puis sur `Download`.

<img alt="Capture d’écran du 2025-10-23 16-22-35" src="https://github.com/user-attachments/assets/015f5085-c369-4cc2-bb7a-c186a77e475e" />

#### **F. Validation de la Configuration Réseau (VLAN)**

C'est l'heure du test ! Nous allons vérifier que notre Proxmox peut communiquer avec notre pfSense à travers le VLAN que nous avons configuré.

1. **Création de l'interface VLAN sur Proxmox** :
    * Nous retournons dans `System > Network`.
    * Nous cliquons sur `Create > VLAN`.
    * Nous configurons l'interface comme suit :
        * **Name** : `vmnets.270` (le nommage `interface.VLAN_ID` est une convention).
        * **VLAN Tag** : `270`.
        * **VLAN raw device** : `vmnets` (le bridge que nous avons créé juste avant).
        * **IPv4/CIDR** : `10.27.0.253/24` (une IP libre sur notre réseau de VMs pour tester).
    * Nous cliquons sur `Create`, puis nous n'oublions pas de cliquer sur **`Apply Configuration`**.
    
<img alt="Capture d’écran du 2025-10-23 16-25-21" src="https://github.com/user-attachments/assets/c4b1ce70-b329-41be-9466-7f21b368ce57" />

> Note : ne pas oublize de `Apply Configuration` et de voir le statut `Active` -> `Yes` à coté du `vmnets.270`

2. **Test de connectivité (Ping)** :
    * Nous sélectionnons notre serveur `hyps2701` et nous ouvrons le `>_ Shell`.
    * Dans le terminal, nous lançons la commande ping vers la passerelle pfSense sur ce VLAN :

        ```bash
        ping 10.27.0.254
        ```

    * Si nous recevons des réponses, c'est un succès ! Cela signifie que notre bridge "VLAN aware" sur Proxmox et notre interface VLAN sur pfSense communiquent parfaitement.
    
<img alt="image" src="https://github.com/user-attachments/assets/1e7b65f4-bdef-4045-9279-740e9d2bbed8" />

Notre hyperviseur Proxmox est maintenant prêt et validé. Nous avons un réseau fonctionnel et un stockage redondant. La prochaine étape sera de déployer notre toute première machine virtuelle Debian

3. **Test de lancement d'une VM**
    * Nous cliquons sur `Create VM` puis rentrons les configurations comme ceci : 

<img alt="Capture d’écran du 2025-10-23 17-44-24" src="https://github.com/user-attachments/assets/e7d82479-f982-4ef8-b76c-e41eaaeac829" />

<img alt="Capture d’écran du 2025-10-23 17-44-27" src="https://github.com/user-attachments/assets/f9beda18-4fe3-4554-9548-f18c2da0c676" />

<img alt="Capture d’écran du 2025-10-23 17-44-36" src="https://github.com/user-attachments/assets/5376498d-d23d-4265-a0d3-040d4b630e43" />

<img alt="Capture d’écran du 2025-10-23 17-51-57" src="https://github.com/user-attachments/assets/33f7854f-f26b-4141-82c3-c15819d8dccd" />

<img alt="Capture d’écran du 2025-10-23 17-52-05" src="https://github.com/user-attachments/assets/0bd5b994-53d4-4697-8d23-ba679dbca2d8" />

    * Nous configurons la VM et pouvons tester la connexion en faisant une recherche sur google

<img alt="Capture d’écran du 2025-10-23 18-09-03" src="https://github.com/user-attachments/assets/6cc04580-213a-48ac-9b36-5325cc83992a" />
