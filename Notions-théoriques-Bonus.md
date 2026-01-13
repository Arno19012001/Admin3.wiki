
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

Phrase orale :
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

Phrase orale :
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

Phrase orale :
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

Phrase orale :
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

Phrase orale :
Les GPO permettent une administration centralisee basee sur la structure AD.
