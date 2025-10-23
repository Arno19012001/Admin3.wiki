# **Notre Documentation pour le Laboratoire 1**

## **Partie 1 : Déploiement et Configuration de notre Firewall pfSense (`fwns2701`)**

Pour cette première partie, notre objectif est de mettre en place le routeur principal de notre infrastructure. Il va gérer les accès externes et les différents réseaux que nous allons créer.

### **A. Pré-requis et Connexion**

1. **Accès à l'environnement** : Pour commencer, nous nous sommes connectés en RDP depuis une machine de l'EPHEC au serveur de rebond de notre groupe (groupe 27). L'adresse que nous avons utilisée est `193.190.65.82:33896` (si ça ne marche pas, il faut utiliser l'adresse `193.190.65.82:33894`).
2. **Accès à Proxmox** : Une fois sur le jump server, nous avons ouvert un navigateur sur l'adresse `https://hyp-01.lab.ephec-ti.be`.
3. **Identification** : Nous nous sommes connectés avec nos identifiants :
    * Utilisateur : `stu27`
    * Mot de passe : `Test1234!` (Nous l'avons bien entendu changé par `********************`)

### **B. Installation de pfSense (via la console Proxmox)**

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
### **C. Configuration Initiale de pfSense (via la console)**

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

### **D. Configuration Avancée de pfSense (via l'interface graphique)**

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

## **Partie 2 : Installation de notre Proxmox (`hyp2701`)**

Maintenant que notre routeur pfSense est prêt, nous allons passer à la deuxième grande étape : l'installation de notre propre hyperviseur Proxmox.

### **A. Lancement et Installation**

1. Sur `hyp-01.lab.ephec-ti.be`, nous allons démarrer notre VM `hyp2701`.
2. Nous lancerons l'installation via la console en choisissant l'option graphique (`Install Proxmox VE (Graphical)`).
3. Lors du choix du disque, nous ferons bien attention à sélectionner le disque de 8Go.

### **B. Configuration Réseau (pendant l'installation)**

C'est l'étape cruciale pour laquelle nous devrons être attentifs.

1. **Interface de Management** : Nous avons déjà identifié dans l'onglet `Hardware` de la VM la carte réseau connectée au `bridge` **`stuMgm`**. C'est celle que nous sélectionnerons.
2. **Paramètres IP** : Voici les informations que nous allons entrer :
    * **Hostname (FQDN)** : `hyps2701.lab.ephec-ti.be`
    * **IP Address** : `172.31.80.27/24`
    * **Gateway** : `172.31.80.254`
    * **DNS Server** : `172.31.80.254`

<img alt="Capture d’écran du 2025-10-23 15-59-01" src="https://github.com/user-attachments/assets/2b156f95-84c7-4fbb-b8ff-99a4fe2a4873" />

<img alt="Capture d’écran du 2025-10-23 15-59-16" src="https://github.com/user-attachments/assets/9ab73776-f217-47cb-bf8a-2feb8ca70788" />

Une fois notre Proxmox installé, voici les prochaines étapes que nous suivrons :

1. Nous connecter à notre propre Proxmox via `https://172.31.80.27:8006`.


2. Créer un Linux Bridge `vmnets`, le rendre "VLAN aware" et le lier à l'interface physique du réseau `stuVmNet`.
3. Configurer notre stockage ZFS en RAID 1 (miroir).
4. Télécharger une image ISO de Debian sur notre stockage.
5. Valider notre configuration VLAN en créant une interface sur Proxmox pour tester le ping vers notre pfSense (`10.27.0.254`).
