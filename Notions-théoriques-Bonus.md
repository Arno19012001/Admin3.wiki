
### ZFS

Principe :
ZFS est a la fois un gestionnaire de volumes et un systeme de fichiers.
Il controle toute la chaine du stockage afin de garantir l'integrite des donnees.

Concepts cles :
- Pool : ensemble de disques
- Vdev : groupe de disques (mirror, raidz)
- Dataset : systeme de fichiers ZFS
- Zvol : volume bloc

Avantages :
- Checksums et auto-reparation
- Snapshots instantanes
- Replication
- Compression

Limites :
- Consommation RAM
- Difficulte de reduction
- Conception initiale importante

ZFS garantit l'integrite des donnees en controlant le stockage du disque jusqu'au fichier.


### LVM

Principe :
LVM est une couche d'abstraction entre les disques physiques et les systemes de fichiers.

Structure :
Disque -> PV -> VG -> LV -> FS

Avantages :
- Extension a chaud
- Flexibilite
- Standard Linux

Limites :
- Pas d'integrite native
- Snapshots lourds

LVM permet de separer le stockage physique du stockage logique pour plus de flexibilite.


### Comparaison ZFS / LVM

ZFS :
- Volumes + systeme de fichiers
- Integrite native
- Snapshots rapides
- Plus gourmand

LVM :
- Volumes uniquement
- Simple et leger
- Tres repandu


### iSCSI

Principe :
iSCSI fournit du stockage bloc a distance via IP.

Concepts :
- Target : serveur
- Initiator : client
- LUN : disque logique

Points importants :
- Le disque est vu comme local
- Le systeme de fichiers est cree cote client
- Fonctionne au niveau bloc

Cas d'usage :
- Virtualisation
- Clusters
- SAN

iSCSI permet de presenter un disque distant comme un disque local via le reseau.

### Active Directory

Principe :
Active Directory est un service d'annuaire centralise.

Elements :
- Domaine
- Controleur de domaine
- OU
- Utilisateurs et groupes

Points cles :
- Authentification Kerberos
- Depend du DNS
- Replication entre DC
- Synchronisation horaire

Active Directory centralise l'identite et les droits dans un environnement Windows.


### GPO

Principe :
Les GPO appliquent des regles centralisees aux utilisateurs et ordinateurs.

Ordre d'application :
Local -> Site -> Domaine -> OU

Notions cles :
- Heritage
- Blocage
- Priorite
- Loopback

Cas d'usage :
- Securite
- Restrictions
- Scripts
- Lecteurs reseau

Les GPO permettent une administration centralisee basee sur la structure AD.

### Définitions

1. Infrastructure & Virtualisation (Proxmox & pfSense)
- Hyperviseur (Proxmox VE) : Système bare-metal gérant les VMs ; permet l'interconnexion réseau via des Linux Bridges
- Linux Bridge : Commutateur virtuel ; doit être configuré en "VLAN Aware" pour supporter la segmentation (tags VLAN)
- Réseaux Dédiés : Séparation physique/logique des trafics : vmnets (VMs), mig (Migration), et san (Stockage)
- pfSense (Pare-feu) : Assure le routage et la sécurité. L'assignation des interfaces se fait via les adresses MAC identifiées sur l'hyperviseur
- Règle DHCP pfSense : Ne jamais activer le DHCP lors de la config CLI initiale ; le faire uniquement via l'interface Web sur le VLAN dédié
- Configuration VLAN : Création d'une interface virtuelle (Tag 220) sur pfSense + Règle pare-feu "Pass All" pour autoriser le trafic
2. Stockage & Clustering
- Cluster Proxmox : Regroupement de nœuds gérés centralement ; une fois créé, il est difficilement modifiable sans réinstallation
- SAN (iSCSI) : Stockage réseau niveau bloc. Nécessite un MTU 9000 (Jumbo Frames) sur le pont réseau pour la performance
- Stockage Partagé (LVM Shared) : Volume LVM créé sur l'iSCSI ; l'option "Shared" est impérative pour permettre la migration sans copie de disque
- Migration à chaud (Live Migration) : Déplace la VM active (RAM) d'un nœud à l'autre sans interruption de service (le disque reste sur le SAN)
- ZFS vs LVM : ZFS offre RAID/Compression/Intégrité (utilisé pour le boot/local) ; LVM est plus standard et léger (utilisé sur le SAN)
3. Active Directory : Théorie & Contrôleur de Domaine
- Contrôleur de Domaine (DC) : Serveur exécutant le rôle AD DS, responsable du cycle de vie de la sécurité (Authentification & Autorisation)
- Authentification vs Autorisation : L'authentification vérifie l'identité (via Kerberos) ; l'autorisation vérifie les accès (via les ACLs)
- Global Catalog (GC) : Réplique partielle (lecture seule) de tous les objets de la forêt ; vital pour les recherches et les logons multi-domaines
- Modèle Multi-Maître : Tout DC peut initier un changement qui sera répliqué aux autres (sauf pour les rôles FSMO)
- Pilotes VirtIO (Windows) : Indispensables sur Proxmox. vioscsi pour voir le disque à l'install, NetKVM pour le réseau après l'install
- GPO (Stratégie de groupe) : Configuration centralisée (Mots de passe, RDP, NTP) appliquée aux OUs (Unités d'Organisation)
4. Les 5 Rôles FSMO (Maîtres d'Opérations)
- Schema Master (Forêt) : Unique maître en écriture de la structure AD (classes/attributs). Panne = Impossible de modifier le schéma
- Domain Naming Master (Forêt) : Unique maître pour ajouter/supprimer des domaines. Panne = Création de domaine impossible
- RID Master (Domaine) : Alloue des pools d'identifiants (RIDs) aux DC. Panne = Création d'objets échoue une fois le pool local vide
- PDC Emulator (Domaine) : Source de temps (NTP), cible prioritaire des GPO, gère les mots de passe urgents. Panne = Dérive horaire, délai de m.à.j mot de passe
- Infrastructure Master (Domaine) : Gère les références inter-domaines (fantômes). Panne = Groupes avec membres d'autres domaines incorrects
- Contrainte IM : Ne pas placer l'Infrastructure Master sur un serveur GC (sauf si tous les DC sont GC) pour éviter les conflits de références
5. Procédures Critiques & SNMP
- Transfert FSMO : Via PowerShell : Move-ADDirectoryServerOperationMasterRole -Identity <Cible> -OperationMasterRole <Role>
- Option -Force : Utilisée uniquement pour saisir (seize) un rôle si le détenteur original est définitivement hors service
- SNMP : Protocole de surveillance. Nécessite l'installation de l'agent snmpd sur les hôtes et sa configuration (écoute IP + communauté)
- LibreNMS : Solution de monitoring (Stack Web Nginx/PHP/MariaDB) qui découvre l'infra via SNMP

### DC
- qu'il faut une IP statique
- que tu dois mettre les roles 
- Mettre le DNS pour l'autre DC si tu join un domaine
- en question supp elle m'a demandé si y avait des contraintes et donc faut parler des versions qui doivent être égale ou supérieure à celle définie pour la forêt
