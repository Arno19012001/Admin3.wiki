# **Documentation du labo 4 - Groupe 27**

**Auteurs:** Arno Stärkel et Clément Vier
**Date de rédaction:** 23/11/2025

## Infrastructure

### **1. Introduction et Objectif**

Ce document décrit l'évolution de notre infrastructure Active Directory. Après avoir déployé un premier Contrôleur de Domaine (DC), l'objectif est désormais d'assurer la **Haute Disponibilité** et la résilience du service d'annuaire.

Nous avons déployé un **second Contrôleur de Domaine** (`dcss2702`) afin de répliquer l'annuaire. Ensuite, nous avons mené une série de tests en simulant la panne du contrôleur principal (`dcss2701`) pour observer et comprendre l'impact de l'indisponibilité des rôles **FSMO** (Flexible Single Master Operations).

### **2. Schéma Réseau**

![labo04](https://github.com/user-attachments/assets/6f5f3230-9249-432c-b4de-e0f3c7fa35e7)

### **3. Plan d'Adressage IP**

Le plan d'adressage intègre désormais le second contrôleur de domaine pour la redondance.

| Réseau (Nom logique) | Description | Adresse Réseau / CIDR | Adresses Statiques Notables |
| :--- | :--- | :--- | :--- |
| **Management (`stuMgm`)** | Administration. | `172.31.80.0/24` | `172.31.80.27` & `.127` |
| **Servers AD (`VLAN 271`)** | Réseau des DCs. | `10.27.1.0/24` | `10.27.1.1` (dcss2701 - DC1) <br> **`10.27.1.2` (dcss2702 - DC2)** |
| **Clients AD (`VLAN 272`)** | Réseau Clients. | `10.27.2.0/24` | `DHCP` <br> `10.27.2.254` (GW) |

### **4. Description des Composants Actifs**

**Contrôleurs de Domaine (Windows Server 2025)**

* **`dcss2701` (DC1)** :
  * Rôle : Contrôleur de domaine principal, DNS, DHCP.
  * Détenteur initial des 5 rôles FSMO.
* **`dcss2702` (DC2)** :
  * **Nouveau :** Serveur additionnel promu contrôleur de domaine.
  * Rôle : Réplication de l'annuaire, DNS secondaire.
  * IP : `10.27.1.2` (DNS Primaire pointant vers `10.27.1.1`).

---

## Étape 1 : Déploiement du Second Contrôleur de Domaine (`dcss2702`)

Pour assurer la redondance, nous avons installé une seconde machine virtuelle Windows Server 2025.

### 1. Configuration IP et Jonction au Domaine

La machine a été configurée avec une IP statique (`10.27.1.2`) et le DC1 comme serveur DNS. Elle a ensuite été jointe au domaine existant `groupe-27.lab`.

<img alt="config_dc02_01" src="https://github.com/user-attachments/assets/7082670a-652c-4a91-a666-c1661a1eb683" />
<img alt="config_dc02_02" src="https://github.com/user-attachments/assets/5c1e2976-2f2c-41de-a53a-84f7594942aa" />

### 2. Installation des Rôles et Promotion

Nous avons installé les rôles AD DS et DNS via le Gestionnaire de Serveur. Lors de la promotion, nous avons choisi l'option **"Ajouter un contrôleur de domaine à un domaine existant"**.

<img alt="config_dc02_03" src="https://github.com/user-attachments/assets/89822040-4f42-4558-89e6-3757e24da563" />
<img alt="config_dc02_04" src="https://github.com/user-attachments/assets/47c625ae-0f58-45d1-a715-c32abb21b038" />

L'assistant a configuré la réplication depuis n'importe quel contrôleur de domaine disponible (ici, `dcss2701`).

<img alt="config_dc02_05" src="https://github.com/user-attachments/assets/86b60b4b-aa42-4561-91e2-a3d38639aa5a" />
<img alt="config_dc02_06" src="https://github.com/user-attachments/assets/85ebc3a6-8b51-4fb4-bbf9-6749d8ccb134" />
<img alt="config_dc02_07" src="https://github.com/user-attachments/assets/5e1a551e-53c4-4640-95f2-73e95ad35e37" />

### 3. Vérification

Après redémarrage, nous avons vérifié la bonne santé du nouveau contrôleur et la présence des deux serveurs dans la console "Utilisateurs et ordinateurs Active Directory".

<img alt="config_dc02_08" src="https://github.com/user-attachments/assets/eb89e020-6a48-4cca-932f-4faba0973d42" />
<img alt="config_dc02_09" src="https://github.com/user-attachments/assets/4ca84e31-7378-4d97-b091-b164fb280200" />
<img alt="config_dc02_10" src="https://github.com/user-attachments/assets/f33a45a8-4987-4b30-a4fe-baaf448f2ff5" />

---

## Étape 2 : Tests des Rôles FSMO (Simulation de Panne)

Active Directory utilise 5 rôles uniques appelés FSMO. Par défaut, ils sont tous détenus par le premier DC (`dcss2701`).
Nous avons vérifié leur emplacement initial avec la commande `netdom query fsmo`.

<img alt="fsmo_01" src="https://github.com/user-attachments/assets/550ff0ba-8185-4122-99e5-5dd5ba2262e9" />

**Scénario de test :** Nous avons éteint le DC1 (`dcss2701`) et tenté d'effectuer des opérations nécessitant ces rôles depuis le DC2 (`dcss2702`) pour observer les erreurs.

### 1. Test du Maître de Schéma (Schema Master)

Ce rôle gère la structure de l'annuaire. Pour le tester, nous avons enregistré la DLL `schmmgmt.dll` et ouvert la console MMC du schéma.
**Résultat :** Impossible de se connecter au contrôleur de schéma ou de modifier un attribut.

<img alt="fsmo_schemaMaster_01" src="https://github.com/user-attachments/assets/5fb0fecc-219b-413c-99e1-afc420abf4d2" />
<img alt="fsmo_schemaMaster_02" src="https://github.com/user-attachments/assets/721fa21e-f390-4094-9cd4-3a08d44974b6" />
<img alt="fsmo_schemaMaster_03" src="https://github.com/user-attachments/assets/51cc7ee9-8499-41e4-aca2-7ef387565e56" />
<img alt="fsmo_schemaMaster_04" src="https://github.com/user-attachments/assets/9e5cc2a9-4459-4afe-80fa-6361b650ce43" />
<img alt="fsmo_schemaMaster_05" src="https://github.com/user-attachments/assets/aaa54600-b903-44fa-a0e4-a4b69f2d021d" />

### 2. Test du Maître d'attribution des noms de domaine (Domain Naming Master)

Ce rôle garantit l'unicité des noms de domaine dans la forêt.
**Résultat :** Dans la console "Domaines et approbations Active Directory", l'accès au maître d'opérations échoue, empêchant l'ajout de nouveaux domaines à la forêt.

<img alt="fsmo_domainNamingMaster_01" src="https://github.com/user-attachments/assets/5bc1c90d-19a6-4100-9454-cdba3dafdb99" />
<img alt="fsmo_domainNamingMaster_02" src="https://github.com/user-attachments/assets/b94473d5-016e-4987-9dcd-29579781491d" />
<img alt="fsmo_domainNamingMaster_03" src="https://github.com/user-attachments/assets/367c2564-54dd-4e25-826d-c01b1db3a2ce" />

### 3. Test du Maître RID (RID Master)

Le Maître RID alloue des blocs d'identifiants (SIDs) aux DCs.
**Résultat :** Nous avons créé une dixaine d'user mais aucune erreur n'est levé. En effet, chaque domain controller à un pool de RID qui lui est propre. Tant que son pool de RID n'est pas vide le `dcss2702` n'a pas besoin de demander de nouveaux RID au RID Master.

<img alt="fsmo_RIDMaster_01" src="https://github.com/user-attachments/assets/3b1a18d7-1234-4e96-9f28-c29987cf3d5d" />
<img alt="fsmo_RIDMaster_02" src="https://github.com/user-attachments/assets/32423652-c880-44a8-917d-e38b3f2ba12f" />
<img alt="fsmo_RIDMaster_03" src="https://github.com/user-attachments/assets/60c4c4e7-0f48-427f-9b0f-68a208d5756f" />
<img alt="fsmo_RIDMaster_04" src="https://github.com/user-attachments/assets/ff3e2235-944b-4c20-99c6-21910ba92c8c" />
<img alt="fsmo_RIDMaster_05" src="https://github.com/user-attachments/assets/7529c210-2c87-4cd6-a633-339f183a0d14" />
<img alt="fsmo_RIDMaster_06" src="https://github.com/user-attachments/assets/83c826ee-bfad-4aaf-9139-b49eddc10f7d" />

### 4. Test de l'Émulateur PDC (PDC Emulator)

C'est le rôle le plus critique (temps, mots de passe, GPO).
**Résultat :** En tentant de modifier une stratégie de groupe (GPO) via la console de gestion, nous obtenons une erreur indiquant que le contrôleur détenant le rôle PDC est indisponible.

<img alt="fsmo_PDCEmulator_01" src="https://github.com/user-attachments/assets/d7f39312-deeb-4b87-be59-f0857bcef601" />
<img alt="fsmo_PDCEmulator_02" src="https://github.com/user-attachments/assets/9a7439b3-d49f-488e-a13e-d2686f724213" />
<img alt="fsmo_PDCEmulator_03" src="https://github.com/user-attachments/assets/8f3fa951-65fb-45fe-ae56-36241cbad454" />

### 5. Test du Maître d'Infrastructure (Infrastructure Master)

Ce rôle gère les références d'objets entre différents domaines (par exemple, un utilisateur du domaine A membre d'un groupe du domaine B).

**Protocole de test :**
Pour tester ce rôle, nous avons temporairement créé un domaine enfant (`test.groupe-27.lab`) et un utilisateur "Bob" dans ce sous-domaine. Nous avons ajouté "Bob" à un groupe global du domaine parent.

**Résultat :**
Lorsque le DC1 (détenteur du rôle) est éteint, le DC2 ne parvient plus à résoudre correctement le nom de l'utilisateur "Bob" dans le groupe. À la place du nom d'utilisateur, l'interface risque d'afficher un SID (Security Identifier) brut ou des informations obsolètes, car le Maître d'Infrastructure n'est plus là pour faire la traduction entre les domaines.

---

## Étape 3 : Basculement des Rôles (Failover)

Afin de garantir la continuité de service lors d'une maintenance planifiée du DC1, nous avons procédé au **transfert** des rôles FSMO vers le DC2 (`dcss2702`).

*(Note : Le transfert se fait lorsque les deux serveurs sont en ligne. En cas de panne définitive, on parlerait de "Saisie" ou "Seizing").*

### 1. Transfert des rôles RID, PDC et Infrastructure

Depuis la console **Utilisateurs et ordinateurs Active Directory** sur le DC2 :

1. Clic droit sur le domaine > **Maîtres d'opérations**.
2. Pour chaque onglet, nous avons cliqué sur **Modifier** pour transférer le rôle du DC1 vers le DC2.

<img alt="fsmo_failover_01" src="https://github.com/user-attachments/assets/5e70b64d-fd57-492e-bebd-82964c8e2682" />
<img alt="fsmo_failover_02" src="https://github.com/user-attachments/assets/c96fb5e1-be24-4718-a0c6-905fb9b9bcfb" />

Une confirmation de succès s'affiche pour chaque rôle transféré.

<img alt="fsmo_failover_03" src="https://github.com/user-attachments/assets/5f9f1d67-4e98-4faf-90da-445d645d9103" />
<img alt="fsmo_failover_04" src="https://github.com/user-attachments/assets/4853f7a6-22f7-4f6b-84a3-34ee6001629d" />

### 2. Transfert du Maître d'attribution des noms de domaine

L'opération se fait depuis la console **Domaines et approbations Active Directory** via le même menu "Maître d'opérations".

<img alt="fsmo_failover_05" src="https://github.com/user-attachments/assets/7b1d162e-8026-4abd-930c-2530d8283560" />

### 3. Vérification finale

Une fois les opérations terminées, nous avons utilisé la commande `netdom query fsmo` sur le DC2 pour confirmer que **`dcss2702` détient désormais les rôles**.

<img alt="fsmo_failover_06" src="https://github.com/user-attachments/assets/576913d2-8385-4e6f-8890-1e091fa3dd2f" />
<img alt="fsmo_failover_07" src="https://github.com/user-attachments/assets/7dccc833-8a2d-47b9-977f-1d15be9d22e1" />

---

## Étape 4 : Procédure de Transfert Complet des Rôles FSMO

Dans un contexte professionnel, il est fréquent de devoir migrer l'intégralité des rôles FSMO vers un nouveau serveur (par exemple lors du remplacement d'un vieux contrôleur de domaine). Voici les deux méthodes pour effectuer cette opération.

### Méthode 1 : Via PowerShell (Recommandée)

C'est la méthode la plus rapide et la plus fiable pour transférer les 5 rôles en une seule commande.

1. Ouvrir PowerShell en tant qu'**Administrateur** sur le contrôleur de domaine de destination (ou n'importe quel membre du domaine avec les outils RSAT).
2. Exécuter la commande suivante (en remplaçant `dcss2702` par le nom du serveur cible) :

    ```powershell
    Move-ADDirectoryServerOperationMasterRole -Identity "dcss2702" -OperationMasterRole 0,1,2,3,4
    ```

    *Légende des numéros :*

    * `0` : PDCEmulator
    * `1` : RIDMaster
    * `2` : InfrastructureMaster
    * `3` : SchemaMaster
    * `4` : DomainNamingMaster

3. Confirmer l'opération en tapant `O` (Oui) ou `A` (Oui pour tout).

### Méthode 2 : Via l'Interface Graphique (GUI)

Cette méthode nécessite d'utiliser trois consoles différentes.

**1. Pour les rôles RID, PDC et Infrastructure :**

* Console : **Utilisateurs et ordinateurs Active Directory**.
* Clic droit sur le domaine > **Maîtres d'opérations**.
* Onglets : RID, Contrôleur de domaine principal, Infrastructure.
* Action : Cliquer sur **Modifier** dans chaque onglet.

**2. Pour le rôle Maître d'attribution des noms de domaine :**

* Console : **Domaines et approbations Active Directory**.
* Clic droit sur la racine "Domaines et approbations..." > **Maître d'opérations**.
* Action : Cliquer sur **Modifier**.

**3. Pour le rôle Maître de Schéma (Cas particulier) :**
Ce rôle est caché par défaut pour éviter les modifications accidentelles.

* **Étape préalable :** Ouvrir une invite de commande (CMD) en admin et taper : `regsvr32 schmmgmt.dll` (Un message de succès doit apparaître).
* Ouvrir une console MMC vide (`Windows + R` > taper `mmc`).
* Fichier > **Ajouter/Supprimer un composant logiciel enfichable**.
* Sélectionner **Schéma Active Directory** et l'ajouter.
* Clic droit sur la racine "Schéma Active Directory" > **Maître d'opérations**.
* Action : Cliquer sur **Modifier**.

---

## Questions / Réponses

**1. What are the impacts of each FSMO role crashing?**

* **Schema Master :** L'impact est faible à court terme pour les utilisateurs. Les administrateurs ne peuvent plus modifier le schéma de l'AD (ex: installer Exchange ou mettre à jour le niveau fonctionnel de la forêt).
* **Domain Naming Master :** Impact faible à court terme. Il devient impossible d'ajouter ou de supprimer des domaines dans la forêt.
* **RID Master :** Impact moyen. Les autres DCs possèdent un pool de RIDs en réserve. Une fois ce pool épuisé, il devient impossible de créer de nouveaux objets (utilisateurs, ordinateurs) dans le domaine.
* **PDC Emulator :** **Impact fort et immédiat.** Les utilisateurs peuvent subir des échecs de connexion (mots de passe changés récemment), des verrouillages de comptes intempestifs et une désynchronisation de l'heure (Time Server). L'édition des GPO devient également impossible.
* **Infrastructure Master :** Impact nul dans un environnement mono-domaine. Dans un environnement multi-domaines, les groupes ne reflèteront pas correctement les membres provenant d'autres domaines (problèmes d'affichage des noms vs SIDs).

**2. What strategies could you put in place to minimize these impacts in an organization?**

1. **Redondance (Multi-DC) :** Toujours déployer au moins deux Contrôleurs de Domaine pour assurer la continuité de l'authentification (LDAP/Kerberos) et la résolution DNS même si un rôle FSMO est indisponible.
2. **Backup et Restauration :** Effectuer des sauvegardes régulières de l'état du système (System State) pour pouvoir restaurer l'annuaire en cas de corruption.
3. **Transfert et Saisie (Seizing) :**
    * En cas de maintenance : Transférer proprement les rôles.
    * En cas de crash définitif : "Saisir" (Seize) les rôles sur le DC survivant via PowerShell ou `ntdsutil` pour rétablir le service complet.
4. **Placement stratégique :** Placer le rôle **PDC Emulator** sur le serveur le plus performant et le plus fiable, car c'est le rôle le plus sollicité.
5. **Monitoring :** Mettre en place une surveillance active des services AD pour détecter rapidement l'indisponibilité d'un DC et agir avant que les pools RID ne soient vides ou que les horloges ne dérivent.

## Conclusion

Ce laboratoire nous a permis de mettre en place la redondance de notre annuaire Active Directory via un second contrôleur. Les tests de simulation de panne ont mis en évidence l'importance critique des rôles FSMO pour l'administration du domaine (création de domaines, modification de schéma, gestion des GPO), bien que l'authentification des utilisateurs continue de fonctionner grâce au second DC.
