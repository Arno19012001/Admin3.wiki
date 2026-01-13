# 1. Vue d'ensemble de l'Infrastructure (La "Big Picture")

Pour l'oral, tu dois être capable de dessiner ou d'expliquer ce schéma sans hésiter.

- **Point d'entrée :** Jump Server (RDP) $\rightarrow$ Réseau Management.
- **Cœur du réseau :** pfSense (`fwns2701`). Il route entre :
    - WAN (Internet)
    - MGM (Management)
    - VMNET (Tronc pour les VLANs 270, 271, 272)
- **Virtualisation :** Cluster Proxmox (`hyps2701` + `hyps2702`).
- **Stockage :**
    - Local (ISO, Backups).
    - Partagé (iSCSI/LVM) pour les disques des VMs $\rightarrow$ Permet la **Live Migration**.
- **Services :**
    - AD (DC1 + DC2) pour l'identité.
    - LibreNMS (Docker) pour le monitoring.

![labo_05](https://github.com/user-attachments/assets/26b7cc6c-2f5a-49e7-a667-eeb2e7409957)

---

# 2. Concepts Clés par Labo (Pour l'écrit et les questions techniques)

## Labo 1 - Bases Virtualisation & Réseau

- **Hyperviseur Type 1 (Bare Metal) :** Proxmox s'installe directement sur le matériel (contrairement à VirtualBox qui est Type 2).
- **Linux Bridge "VLAN Aware" :** C'est un switch virtuel.
    - Il permet de faire passer plusieurs VLANs sur une seule interface physique.
    - Côté pfSense, on crée des sous-interfaces (VLANs).
- **Adressage CIDR :** Comprendre les masques (/24) et les passerelles.

## Labo 2 - Clustering & SAN

- **Cluster :** Regroupement d'hyperviseurs. Permet la gestion centralisée et la migration.
- **SAN (Storage Area Network) :**
    - Protocole : **iSCSI** (Block level storage).
    - **MTU 9000 (Jumbo Frames) :** *Question piège classique.* On l'active sur le réseau de stockage pour améliorer les performances (moins d'en-têtes, plus de données par paquet) car le stockage génère beaucoup de trafic.
- **LVM Partagé :** Nécessaire pour que les deux nœuds Proxmox voient le même disque iSCSI. Indispensable pour la **Live Migration** (déplacer une VM sans l'éteindre).

## Labo 3 - Active Directory (AD) - Les Fondations

- **Rôle de l'AD :** Centraliser les identités (Utilisateurs/Ordinateurs) et la sécurité.
- **DNS :** **Vital.** Sans DNS, l'AD ne fonctionne pas (les clients ne trouvent pas le DC).
    - Le DC doit être son propre DNS (ou pointer vers l'autre DC).
- **Structure Logique :** Forêt $\rightarrow$ Domaine $\rightarrow$ OU (Unités d'Organisation).
    - *Note :* On applique des GPO sur des OU, pas sur des groupes ou des dossiers "Builtin".
- **Groupes :**
    - **Sécurité :** Pour gérer les permissions (accès fichiers).
    - **Distribution :** Uniquement pour les emails.
- **GPO (Stratégies de groupe) :** Configuration centralisée (ex: fond d'écran, complexité MDP, activer RDP).
    - *Computer Config :* Appliqué au démarrage.
    - *User Config :* Appliqué à l'ouverture de session.

## Labo 4 - AD Avancé - FSMO & Redondance

- **Redondance :** Avoir 2 DCs permet de continuer à authentifier les utilisateurs si l'un tombe.
- **Les 5 Rôles FSMO (Flexible Single Master Operations) :** À connaître par cœur.
    1. **Schema Master :** Structure de l'AD (unique par forêt).
    2. **Domain Naming Master :** Ajout/Retrait de domaines (unique par forêt).
    3. **PDC Emulator :** Le plus critique (Temps, Mots de passe, GPO).
    4. **RID Master :** Distribue les IDs uniques (SIDs) pour les nouveaux objets.
    5. **Infrastructure Master :** Gère les références entre domaines.
- **Panne FSMO :**
    - Si le PDC tombe : Problèmes de login immédiats, décalage horaire.
    - Si le RID tombe : Impossible de créer de nouveaux utilisateurs (après épuisement du pool).
- **Transfert vs Saisie (Seize) :** On *transfère* pour une maintenance, on *saisit* si le vieux serveur est mort définitivement.

## Labo 5 - Monitoring & SNMP

- **Architecture :** Manager (LibreNMS) $\leftrightarrow$ Agent (snmpd sur Proxmox).
- **SNMP (Simple Network Management Protocol) :**
    - **OID (Object ID) :** L'adresse numérique d'une info (ex: `.1.3.6…` = CPU).
    - **MIB (Management Information Base) :** Le dictionnaire qui traduit l'OID en texte lisible.
    - **Community String :** Le "mot de passe" (ex: `public`).
- **Versions :**
    - **v2c :** Communauté en clair (pas sécurisé).
    - **v3 :** Chiffrement + Authentification (Sécurisé).
- **Docker :** Utilisé pour déployer LibreNMS rapidement (conteneurisation).

---

# 3. Questions Types pour l'Oral (Prépare tes réponses)

L'examinateur va pointer un élément de ta documentation et te poser une question "Pourquoi" ou "Et si".

**Réseau & Firewall :**
- *"Pourquoi avoir utilisé un Bridge VLAN Aware sur Proxmox ?"* -> Pour éviter de créer 10 bridges si on a 10 VLANs. C'est le switch virtuel qui gère les tags.
- *"Comment ta VM Windows sort-elle sur Internet ?"* -> VM (VLAN 272) -> Bridge Proxmox -> Interface Physique -> pfSense (Routing/NAT) -> WAN.

**Proxmox & Stockage :**
- *"Pourquoi as-tu séparé le réseau de migration et le réseau de stockage ?"* -> Pour la performance et la stabilité. Si le stockage sature, je ne veux pas que ça plante la gestion du cluster.
- *"J'éteins `hyps2701`. Que se passe-t-il pour la VM qui tourne dessus ?"* -> Elle s'arrête (sauf si la HA est configurée, elle redémarrera sur l'autre). Si je fais une migration manuelle avant, pas de coupure (grâce au stockage partagé).

**Active Directory :**
- *"J'éteins `dcss2701` (qui a les rôles FSMO). Est-ce que Jean-Michel de la compta peut encore se connecter ?"* -> **OUI**, grâce à `dcss2702` qui gère l'authentification.
- *"Peut-on créer un nouvel utilisateur si le RID Master est éteint ?"* -> Oui, temporairement, tant que le pool de RID local du DC survivant n'est pas vide.
- *"Pourquoi avoir mis le client DNS sur `127.0.0.1` sur tes DCs ?"* -> Pour qu'ils s'interrogent eux-mêmes ou l'autre DC, mais surtout pas un DNS externe (Google) qui ne connaît pas le domaine `.lab`.

**Monitoring :**
- *"Quelle est la différence entre un `Get` SNMP et un `Trap` SNMP ?"* -> `Get` = Le serveur demande l'info (Polling). `Trap` = L'équipement envoie une alerte spontanée (ex: lien down).

---

# 4. Points d'attention pour réussir

1. **Maîtrise ton plan d'adressage :** Ne confonds pas tes IPs de management (172.x) et tes IPs de service (10.x).
2. **Sois honnête :** Si une partie ne marche pas, dis-le et explique pourquoi (diagnostic). C'est mieux que de cacher le problème.
3. **Vocabulaire :** Utilise les bons termes (Pont/Bridge, Tagging, Routage, Réplication, Latence).
4. **Documentation :** Assure-toi que tes schémas sont à jour. L'examinateur aura ta documentation sous les yeux.
