# **Configuration de l'Accès VPN distant (OpenVPN)**

Notre infrastructure n'est actuellement accessible que depuis le réseau de l'EPHEC via le jump server. Pour pouvoir administrer notre laboratoire depuis n'importe quelle connexion internet (depuis chez nous, en 4G, etc.), nous allons mettre en place un serveur VPN sur notre pare-feu pfSense.

L'objectif est de créer un tunnel chiffré et sécurisé entre notre ordinateur personnel et notre réseau de laboratoire.

## **A. Principe de Fonctionnement et Pré-requis (PKI)**

Pour sécuriser la connexion, OpenVPN utilise un système de certificats (une infrastructure à clés publiques ou PKI). Nous devons créer :

1. **Une Autorité de Certification (CA)** : C'est notre "bureau des passeports". Elle va signer et garantir l'identité de notre serveur et de nos utilisateurs.
2. **Un Certificat Serveur** : La "carte d'identité" de notre serveur VPN pfSense.
3. **Un Certificat par Utilisateur** : La "carte d'identité" pour chacun de nous (Arno et Clément) afin de nous connecter.

## **B. Étape 1 : Création de l'Autorité de Certification (CA)**

1. **Navigation** : Sur l'interface web de pfSense, nous allons dans `System > Cert. Manager`.
2. **Ajout de la CA** : Dans l'onglet `CAs`, nous cliquons sur `Add`.
3. **Configuration** :
    * **Descriptive name** : `LaboVPN_CA` (un nom clair pour nous).
    * **Method** : `Create an internal Certificate Authority`.
    * Nous remplissons les champs d'identification (Country Code: `BE`, State: `Hainaut`, City: `Mons`, Organization: `Groupe27-EPHEC`). Ces informations servent à identifier notre CA.
    * Nous laissons les autres options par défaut et cliquons sur `Save`.

> `[Ajoutez ici une capture d'écran de la création de la CA]`

## **C. Étape 2 : Création du Certificat Serveur**

1. **Navigation** : Toujours dans `System > Cert. Manager`, nous allons dans l'onglet `Certificates`.
2. **Ajout du certificat** : Nous cliquons sur `Add`.
3. **Configuration** :
    * **Method** : `Create an internal Certificate`.
    * **Descriptive name** : `pfSense-VPN-Server`.
    * **Certificate authority** : Nous sélectionnons la CA que nous venons de créer (`LaboVPN_CA`).
    * **Common Name** : `vpn.groupe27.lab` (une adresse descriptive pour notre serveur).
    * Dans la section "Certificate Type", nous choisissons `Server Certificate`.
    * Nous sauvegardons.

## **D. Étape 3 : Configuration du Serveur OpenVPN**

C'est ici que nous allons configurer le service VPN lui-même.

1. **Navigation** : Nous allons dans `VPN > OpenVPN`.
2. **Ajout du serveur** : Dans l'onglet `Servers`, nous cliquons sur `Add`.
3. **Configuration** :
    * **Server mode** : `Remote Access (SSL/TLS + User Auth)`.
    * **Backend for Authentication** : `Local Database`.
    * **Interface** : `WAN`. Le serveur doit écouter les connexions entrantes depuis Internet.
    * **Protocol** : `UDP on IPv4 only`.
    * **Local port** : `1194` (port standard d'OpenVPN).
    * **TLS Configuration** :
        * Nous décochons `Use a TLS Key`.
        * **Peer Certificate Authority** : Nous sélectionnons notre `LaboVPN_CA`.
        * **Server Certificate** : Nous sélectionnons notre `pfSense-VPN-Server`.
    * **Tunnel Network** : **C'est très important**. Nous devons définir un nouveau réseau virtuel pour les clients VPN. Il ne doit pas exister ailleurs. Nous utilisons `10.27.250.0/24`. Chaque client connecté recevra une IP dans ce réseau.
    * **Redirect IPv4 Gateway** : Nous cochons cette case. Cela forcera tout le trafic de notre ordinateur (une fois connecté au VPN) à passer par le tunnel. C'est plus sécurisé.
    * **Local Network(s)** : Nous indiquons ici les réseaux de notre labo auxquels nous voulons accéder. Nous mettons : `10.27.0.0/24, 172.31.80.0/24`.
    * **DNS Servers** : Nous fournissons une adresse DNS pour que nous puissions résoudre les noms. Nous ajoutons `10.27.0.254` (l'IP de notre pfSense sur le réseau des VMs).
    * Nous sauvegardons.

> `[Ajoutez ici une capture d'écran de la configuration du serveur OpenVPN]`

## **E. Étape 4 : Création des Règles de Pare-feu**

Le serveur est configuré, mais le pare-feu bloque encore les connexions. Nous devons créer deux règles.

1. **Règle sur l'interface WAN** :
    * Nous allons dans `Firewall > Rules`, onglet `WAN`.
    * Nous cliquons sur `Add`.
    * **Action**: `Pass`
    * **Protocol**: `UDP`
    * **Destination**: `WAN Address`
    * **Destination Port Range**: `1194`
    * **Description**: `Allow OpenVPN connections`.
    * Nous sauvegardons et appliquons. Cette règle autorise les connexions VPN à arriver sur notre pare-feu.

2. **Règle sur l'interface OpenVPN** :
    * Nous allons dans `Firewall > Rules`, onglet `OpenVPN`.
    * Nous cliquons sur `Add`.
    * **Action**: `Pass`
    * **Protocol**: `Any`
    * **Source**: `Any`
    * **Destination**: `Any`
    * **Description**: `Allow all traffic from VPN clients`.
    * Nous sauvegardons et appliquons. Cette règle autorise les clients connectés au VPN à communiquer avec nos réseaux internes.

> `[Ajoutez ici une capture d'écran des deux règles de pare-feu]`

## **F. Étape 5 : Création des Utilisateurs et de leurs Certificats**

1. **Navigation** : Nous allons dans `System > User Manager`.
2. **Ajout d'un utilisateur** : Nous cliquons sur `Add`.
    * Nous créons un utilisateur pour `arno` et un pour `clement` (un par un).
    * Nous remplissons `Username` et un mot de passe solide.
    * **Crucial** : Nous cochons la case `Click to create a user certificate`.
    * Dans la section qui apparaît, nous donnons un nom descriptif (ex: `clement-vpn`), nous vérifions que la CA est bien `LaboVPN_CA`, et nous sauvegardons.

## **G. Étape 6 : Exportation de la Configuration pour nos Ordinateurs**

Pour nous connecter, nous avons besoin d'un fichier de configuration. pfSense a un outil génial pour ça.

1. **Installation du package** : Nous allons dans `System > Package Manager > Available Packages`. Nous cherchons `openvpn-client-export` et nous l'installons.
2. **Exportation** :
    * Une fois installé, un nouvel onglet apparaît dans `VPN > OpenVPN > Client Export`.
    * En bas de la page, nous trouverons nos utilisateurs (`arno`, `clement`).
    * Pour chacun, nous téléchargeons le fichier de configuration `Most Clients`.
    * Ce fichier `.ovpn` contient tout le nécessaire (certificats, configuration) pour se connecter.

## **H. Étape 7 : Connexion et Test**

1. **Installation du client** : Sur nos ordinateurs personnels (Windows, macOS, Linux), nous installons un client OpenVPN, comme **OpenVPN Connect** (le client officiel) ou **Viscosity**.
2. **Importation** : Nous importons le fichier `.ovpn` que nous venons de télécharger.
3. **Test** :
    * Nous nous déconnectons du réseau de l'EPHEC (par exemple, en utilisant la 4G de notre téléphone).
    * Nous lançons la connexion VPN. Le client nous demandera notre nom d'utilisateur et notre mot de passe.
    * Une fois connectés, nous devrions pouvoir :
        * Pinger les adresses de notre labo : `ping 10.27.0.254` ou `ping 172.31.80.27`.
        * Accéder aux interfaces web : `http://172.31.80.227` (pfSense) ou `https://172.31.80.27:8006` (Proxmox).

Si tout cela fonctionne, félicitations ! Vous avez maintenant un accès sécurisé à votre infrastructure depuis n'importe où dans le monde.
