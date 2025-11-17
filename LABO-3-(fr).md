
### Storage Modification

Allez dans la zone de stockage ZFS et vérifier qu'elle est bien vide. Ensuite aller dans hyps01 > disk > ZFS puis cliquez sur la pool que nous voulons supprimer puis en haut à droite sur le menu déroulant destroy pool ensuite retourner dans disk et wipe les disk concernés.

Pour créer un nouveau directory on va dans disk directory > create directory puis on met les infos puis on prend le chemin du directory qu'on vient de créer.

images :
<img alt="creation_directory_cluster-27_02" src="https://github.com/user-attachments/assets/866246aa-db9d-4647-ae52-db03b4bec5da" />
<img alt="creation_directory_cluster-27_01" src="https://github.com/user-attachments/assets/8be9cb8b-590f-44f4-bbef-a1b779153890" />
<img alt="creation_directory_hyps2701_02" src="https://github.com/user-attachments/assets/88333371-46b8-40dc-b7f5-0b4a18fafde4" />
<img alt="creation_directory_hyps2701_01" src="https://github.com/user-attachments/assets/6b7ae38e-3aec-4836-9929-c06f59bc73d2" />

### Création des vlans 271 et 272

Création de deux Linux Vlan sur l'hyps2701 puis création des vlans sur le fwns2701 avec activation du service DHCP et config d'une règle firewall : pass any any

images :
<img alt="creation_vlans_hyps2701_04" src="https://github.com/user-attachments/assets/80d9c67b-e143-49fc-b070-e717aaba0cc6" />
<img alt="creation_vlans_hyps2701_03" src="https://github.com/user-attachments/assets/20595b4b-0d34-42e1-a782-ec4e4a80194d" />
<img alt="creation_vlans_hyps2701_01" src="https://github.com/user-attachments/assets/ed61172f-5d5f-4198-a2d3-e02103fe4f4a" />
<img alt="creation_vlans_hyps2701_02" src="https://github.com/user-attachments/assets/b63f1867-3029-4f00-ade4-19754524ac88" />
<img alt="creation_vlans_fwns2701_04" src="https://github.com/user-attachments/assets/dfa727d0-9bf7-45c5-80e3-0a75372ed6df" />
<img alt="creation_vlans_fwns2701_03" src="https://github.com/user-attachments/assets/7b59b61f-55e7-41fe-af73-9668e7c62afb" />
<img alt="creation_vlans_fwns2701_01" src="https://github.com/user-attachments/assets/4c77bd0c-1d6c-4574-8bb8-5d1d6340ec75" />
<img alt="creation_vlans_fwns2701_02" src="https://github.com/user-attachments/assets/e586142d-8e0d-4e52-805b-0f38ca84f634" />
<img alt="creation_vlans_fwns2701_08" src="https://github.com/user-attachments/assets/cbf95e4a-9075-4941-baf5-ac865c62ef26" />
<img alt="creation_vlans_fwns2701_07" src="https://github.com/user-attachments/assets/d7b237a5-5905-43e5-b834-e8a908b1e407" />
<img alt="creation_vlans_fwns2701_06" src="https://github.com/user-attachments/assets/642a3384-6abc-4e8c-9842-b945dcafebc4" />
<img alt="creation_vlans_fwns2701_05" src="https://github.com/user-attachments/assets/fd680368-a6c9-4bca-a5fa-d73db8e8838e" />
<img alt="creation_vlans_fwns2701_12" src="https://github.com/user-attachments/assets/aca66c37-44b5-4523-8ab1-d136d2e9ebc4" />
<img alt="creation_vlans_fwns2701_11" src="https://github.com/user-attachments/assets/62bb435d-5e86-4fed-9897-0e94bb6212dc" />
<img alt="creation_vlans_fwns2701_10" src="https://github.com/user-attachments/assets/7dcd6a93-ac86-4d78-a772-065b46098f68" />
<img alt="creation_vlans_fwns2701_09" src="https://github.com/user-attachments/assets/876dfd7d-0454-4034-be1b-d3413c95fd3a" />

### Installation Windows

Dans le directory qu'on vient de créer il faut aller dans iso image et download from url
Il y a deux chose à télécharger : l'image de Windows Server 2025 et l'image virt0-win pour le hardware virtuel

images :
<img alt="download-iso_vort0-win_01" src="https://github.com/user-attachments/assets/e6a31c24-b6ab-42b7-9ae8-3f68adb615e8" />
<img alt="download-iso_win-server_01" src="https://github.com/user-attachments/assets/bc10ad30-6c49-4578-87ef-f27478cd81f8" />

Création du Server
images :
<img alt="creation_server_05" src="https://github.com/user-attachments/assets/d9a894df-a06c-45da-ac36-45c769139a13" />
<img alt="creation_server_04" src="https://github.com/user-attachments/assets/b1cfe3d5-b125-47bb-9fc2-6ab4de3bd1bb" />
<img alt="creation_server_03" src="https://github.com/user-attachments/assets/00bb6a42-3c88-4354-8877-c905d2f8fdd8" />
<img alt="creation_server_02" src="https://github.com/user-attachments/assets/f20a6438-1895-4cfd-b801-88cafe793778" />
<img alt="creation_server_01" src="https://github.com/user-attachments/assets/b942e0f7-b735-4b54-ac7e-9ea7aa284cea" />
<img alt="creation_server_06" src="https://github.com/user-attachments/assets/6d0d2904-947d-4a07-9d71-a5f5b1d4f372" />

### Config de l'installation

Une fois lancé, on sélectionne français(Belgique), puis on laisse les trucs par défaut et à l'étape du choix de l'installation on choisit standard avec la version graphique.
Pour la selection du disque il faut commencer par installer les drivers nécessaires. Aller dans D:\vioscsi\2k25\amd64 puis installer le drive compatible. Ensuite le disque sera visible dans la selection.
Installer encore deux drivers supplémentaires : D:\NetKVM\2k25\amd64 et D:\Balloon\2k25\amd64 pour respectivement le networking et le memory ballooning.
Continuer l'installation avec les paramètres par défauts et valider l'installation.

A la fin de l'installation et du redémarrage : définir un mdp (ajouter `27` à la fin du mot de passe général pour suivre les restrictions)
Pour déverrouiller la session il faut taper ctrl+alt+del mais pas possible au clavier donc utiliser le raccourci novnc
On se login à notre session administrator.
Pour la fenêtre send diagnostic data mettre required only puis accept. Après cette étape le serveur manageur se lance et on peut fermer la fenetre try windows administrator.

images : 
<img alt="installation_win_server_05_01" src="https://github.com/user-attachments/assets/056f9201-ef89-4fe2-bcc5-704a92e89661" />
<img alt="installation_win_server_07" src="https://github.com/user-attachments/assets/c803b4b3-c207-41b7-938e-896b0c5f70c0" />
<img alt="installation_win_server_06" src="https://github.com/user-attachments/assets/c736180a-ebe5-417d-ae6d-13a6d8f78e72" />
<img alt="installation_win_server_05" src="https://github.com/user-attachments/assets/c3544804-2a1c-42d6-93d5-ad60bc6a7537" />
<img alt="installation_win_server_04" src="https://github.com/user-attachments/assets/4815381a-3115-4dea-92a4-26be8fe7539d" />
<img alt="installation_win_server_03" src="https://github.com/user-attachments/assets/e49c5cc9-4592-4803-8bd2-cb4b89625a08" />
<img alt="installation_win_server_02" src="https://github.com/user-attachments/assets/17ade9b2-9bf7-48ef-86b2-53f230ebd5f5" />
<img alt="installation_win_server_01" src="https://github.com/user-attachments/assets/d8ab5e62-7c3a-4b9e-96eb-9c32cd7dddb6" />


### Configuration du serveur Domain Controller

1) Définir le nom du serveur en suivant les conventions de nommage ici dcss2701 : "dcs" pour Domain Controller Server, "s" pour student, "27" pour notre GID et "01" pour son id.
2) Mettre la bonne plage horaire
3) Pour mettre en place l'ip il faut aller dans paramètres > Network Internet > Ethernet > IP assigment > IP : 10.27.1.1, Gateway : 10.27.1.254, DNS 10.27.1.254
4) Après avoir mis ça en place on va vérifier la connectivité avec un ping vers google.com
5) Redémarrez la machine pour mettre à jour son nom
6) Mettre à jour le serveur

images : 
<img alt="config_dc_06" src="https://github.com/user-attachments/assets/7631eaf2-25e6-4ea3-bfbb-9fe1f92fe2d4" />
<img alt="config_dc_07" src="https://github.com/user-attachments/assets/67c986a4-4058-4fa8-9cdc-c2be042a4f3c" />
<img alt="config_dc_05" src="https://github.com/user-attachments/assets/6b993364-6515-4c0e-9dd9-25bf4a32e9e8" />
<img alt="config_dc_04" src="https://github.com/user-attachments/assets/439e12e8-6c10-496b-91d4-980f9a9173ff" />
<img alt="config_dc_03" src="https://github.com/user-attachments/assets/c7ede73d-e770-4f92-82ff-e598f294542d" />
<img alt="config_dc_02" src="https://github.com/user-attachments/assets/0df15a8a-9bbe-4fc8-8af8-448dd107a1ac" />
<img alt="config_dc_01" src="https://github.com/user-attachments/assets/c270349a-76c4-48df-8282-43d70d63cb0a" />

### Mettre à jour les drivers manquants
Voir https://pve.proxmox.com/wiki/Windows_2025_guest_best_practices#Check_for_missing_drivers
```
Check for missing drivers

    See also: [Paravirtualized Block Drivers for Windows](https://pve.proxmox.com/wiki/Paravirtualized_Block_Drivers_for_Windows)

Unknown device in device manager
Make sure to include subfolders

Go to the Device Manager to see if there are any drivers missing. For any unknown device:

    Right click an select "Update driver".
    Select "Browse my computer for driver software".
    Select the Driver CD. Make sure that "Include subfolders" is checked.
    Once a driver has been found you might be prompted with a security warning asking if you "Would like to install this device software". Click "Install".
```

images : 
<img alt="Win10_update_driver_cd_selection" src="https://github.com/user-attachments/assets/0800e5a2-f514-407e-bb09-aef5d18a8d05" />
<img alt="Win10_unknown_dev" src="https://github.com/user-attachments/assets/a0f7f482-dbf9-4d8f-9fba-6846dfed5a90" />

### Configuration des rôles du Serveur

1) Aller dans Manage et puis Add Roles en Features 
Vérifier que les dernières maj de sécurités ont été installées. Sélectionner « Role-based or feature-based ». Il faut ensuite
sélectionner le serveur (à ce stade il ne devrait en proposer qu’un seul). Pour les roles du serveur, il faut selectionner Active Directory Domain Service, DNS Server, DHCP Server et File Server (File and Storage Services > File and iSCSI Services > File Server). Pour les features, laisser par défaut. Avancer jusqu'à l'installation et activer le redémarrage automatique puis installer.

images : 
<img alt="config_dc_09" src="https://github.com/user-attachments/assets/892b302f-fbff-4f3f-be92-cf74811e5990" />
<img alt="config_dc_08" src="https://github.com/user-attachments/assets/6e3a71c2-1529-448e-a227-625a4fbf0b47" />
<img alt="config_dc_07" src="https://github.com/user-attachments/assets/d45afbe8-3b18-42d3-b30d-946763b59327" />
<img alt="config_dc_06" src="https://github.com/user-attachments/assets/a84c8202-34eb-4d83-9d31-a7ff4478076f" />
<img alt="config_dc_05" src="https://github.com/user-attachments/assets/0c099111-47bd-4146-853f-f016b06d74d1" />
<img alt="config_dc_04" src="https://github.com/user-attachments/assets/c5e708c8-8db2-4dbc-9e6b-0281f25f0ae8" />
<img alt="config_dc_03" src="https://github.com/user-attachments/assets/86a196e2-cc6d-4ba2-8eb2-59cc25788008" />
<img alt="config_dc_02" src="https://github.com/user-attachments/assets/0a7e6399-4533-43b1-abf3-92d05c94d04a" />
<img alt="config_dc_01" src="https://github.com/user-attachments/assets/a5a5d834-99df-4327-9180-97f8c8d57a31" />

2) Promouvoir notre serveur au role de domain controller
Sélectionner "créer un nouveau domaine dans une nouvelle forêt" et choisir un FQDN : `groupe-27.lab`. On choisi le niveau fonctionnel de notre forêt, ici "Windows Server 2025". Créer un mdp de restoration pour notre DC (le même que celui du compte Administrateur local). Vous aurez probablement un avertissement qui vous dit qu’une délégation n’a pas pu être créée dans la zone parent ; c’est normal et même préférable en général. Pour des raisons de compatibilité, le domaine doit avoir un nom NetBIOS ; l’assistant le dérive à partir du nom DNS, il n’y a généralement pas de raison de le changer. Pour les emplacements des fichiers : il n’est pas essentiel de changer l’emplacement de ces dossiers. Enfin, lancer l'installation et le redémarrage automatique de notre serveur.

images : 
<img alt="config_dc_16" src="https://github.com/user-attachments/assets/1a8a1591-26af-4f4b-a07a-b3d6a954d796" />
<img alt="config_dc_15" src="https://github.com/user-attachments/assets/4a7f4291-e266-4e00-a438-a908562b27e9" />
<img alt="config_dc_14" src="https://github.com/user-attachments/assets/c8fad825-6fb2-423b-8aaa-3b5cb4281b1a" />
<img alt="config_dc_13" src="https://github.com/user-attachments/assets/46555bfd-643c-49f0-b1be-7328b0c14305" />
<img alt="config_dc_12" src="https://github.com/user-attachments/assets/fced1678-288a-4e36-ab98-b7c5bbb7d3d3" />
<img alt="config_dc_11" src="https://github.com/user-attachments/assets/6a9d24ac-a835-470c-939c-6737332dd049" />
<img alt="config_dc_10" src="https://github.com/user-attachments/assets/cc6c4f97-3b91-4250-9f8f-d77531c87769" />

3) Vérifier l'installation du DC
Lancer les commandes `dcdiag` et `dcdiag /test:DNS` pour vérifier la bonne installation de notre DC. Vérifier que la commande renvoie bien "passed test".

4) BONUS : config DHCP
Compléter la config de base du service DHCP en acceptant les paramètres par défaut et commit.

images : 
<img alt="config_dc_17" src="https://github.com/user-attachments/assets/852a7ed6-865e-453a-9396-f128724db36d" />

### Managing AD with the ADUC Console
A la racine de notre domaine, créer 3 OU : AD_users, AD_groups et AD_computers. Ensuite créer un user (dans AD_users) au nom de Clément et un groupe "students" (dans AD_groups). Ajouter l'utilisateur Clément au groupe students.

images : 
<img alt="config_aduc_10" src="https://github.com/user-attachments/assets/73b2d665-4a36-4940-a010-f491c9c783cc" />
<img alt="config_aduc_09" src="https://github.com/user-attachments/assets/7731cfd3-b0cf-4494-a890-c2e1d99a6c9b" />
<img alt="config_aduc_08" src="https://github.com/user-attachments/assets/7880b913-cf93-4a21-bedc-8d4877b65914" />
<img alt="config_aduc_07" src="https://github.com/user-attachments/assets/36a09430-b6fc-4fa5-9415-40801aa086c8" />
<img alt="config_aduc_06" src="https://github.com/user-attachments/assets/0ce34eaa-30a1-4a9d-b77e-f9936e1c6bda" />
<img alt="config_aduc_05" src="https://github.com/user-attachments/assets/058750ae-e03a-4b2a-baae-21e59ae1406c" />
<img alt="config_aduc_04" src="https://github.com/user-attachments/assets/545e3808-c0ce-4184-8849-ccd404c2bdb7" />
<img alt="config_aduc_03" src="https://github.com/user-attachments/assets/883ef044-345f-4d00-9a16-1dcfd1e0b490" />
<img alt="config_aduc_02" src="https://github.com/user-attachments/assets/b7501f02-949b-4954-b1fc-0f318bb066a4" />
<img alt="config_aduc_01" src="https://github.com/user-attachments/assets/78e19a70-7f6d-4093-be0b-81ae4f7d16f1" />

### Création du client Workstation
On créé un deuxième serveur windows qui servira de client à l'active directory.

images : 
<img width="1920" height="1080" alt="creation_clw_06" src="https://github.com/user-attachments/assets/bdc9287a-7c75-4d45-9abb-3031d5363ea0" />
<img width="1920" height="1080" alt="creation_clw_05" src="https://github.com/user-attachments/assets/1bec1a0f-f210-4335-8437-ab69c2f008fe" />
<img width="1920" height="1080" alt="creation_clw_04" src="https://github.com/user-attachments/assets/79b43da2-d06e-442e-9393-c3e1a4da6bb5" />
<img width="1920" height="1080" alt="creation_clw_03" src="https://github.com/user-attachments/assets/35f61179-960d-4626-844a-6091fd7f3b1d" />
<img width="1920" height="1080" alt="creation_clw_02" src="https://github.com/user-attachments/assets/05dc1ee8-7370-4186-8b0a-de7412c23292" />
<img width="1920" height="1080" alt="creation_clw_01" src="https://github.com/user-attachments/assets/7358c2c0-4c4a-4966-94ad-ca85017a6e86" />

On paramètre son installation comme le premier serveur

images : 
<img width="1920" height="1080" alt="install_clw_07" src="https://github.com/user-attachments/assets/69aaa8a6-5946-44ec-8c90-71747395b609" />
<img width="1920" height="1080" alt="install_clw_06" src="https://github.com/user-attachments/assets/bda11fd2-9210-48bc-82c7-e8e56f24befa" />
<img width="1920" height="1080" alt="install_clw_05" src="https://github.com/user-attachments/assets/f648b154-33ca-4619-ab8c-418cb952068c" />
<img width="1920" height="1080" alt="install_clw_03" src="https://github.com/user-attachments/assets/ce77fa5f-a9c1-4fc4-8f00-341f48264b61" />
<img width="1920" height="1080" alt="install_clw_04" src="https://github.com/user-attachments/assets/e1efdb14-b9a3-4ed7-81f7-4513806c70af" />
<img width="1920" height="1080" alt="install_clw_02" src="https://github.com/user-attachments/assets/fcc651d2-fbea-4684-8f16-73843a89e7ee" />
<img width="1920" height="1080" alt="install_clw_01" src="https://github.com/user-attachments/assets/197e0d24-f77e-4f0b-a5c5-20d299388d36" />

On configure la machine pour que l'AD soit son DNS puis on rejoint le domaine que l'on a créé précédement. Une fois rejoint, on vérifie cela depuis l'AD et on déplace la machine (dans l'ADUC) dans notre OU "AD_computers".

images : 
<img width="1920" height="1080" alt="config_clw_12" src="https://github.com/user-attachments/assets/30320aba-c26b-429d-bdd7-a069aac14c63" />
<img width="1920" height="1080" alt="config_clw_11" src="https://github.com/user-attachments/assets/29740906-ca53-4a25-b870-17ee4ce82f58" />
<img width="1920" height="1080" alt="config_clw_10" src="https://github.com/user-attachments/assets/35f37f16-409c-4bf9-a7fc-cade68d843dd" />
<img width="1920" height="1080" alt="config_clw_09" src="https://github.com/user-attachments/assets/a89382ea-af24-460f-a958-6bc57cd4cbd4" />
<img width="1920" height="1080" alt="config_clw_08" src="https://github.com/user-attachments/assets/c49da780-fad5-4d66-a9c3-b5d1b206a4d3" />
<img width="1920" height="1080" alt="config_clw_07" src="https://github.com/user-attachments/assets/40c7599a-6ccf-4015-bdd6-f8f04c26d9c1" />
<img width="1920" height="1080" alt="config_clw_06" src="https://github.com/user-attachments/assets/f2384223-1a26-4e07-80b4-f8825db16f51" />
<img width="1920" height="1080" alt="config_clw_05" src="https://github.com/user-attachments/assets/dc3df06f-623d-4f27-b9d0-4dba9b9f08b1" />
<img width="1920" height="1080" alt="config_clw_04" src="https://github.com/user-attachments/assets/cf638328-b8de-4931-b4fe-c560aaf31bc3" />
<img width="1920" height="1080" alt="config_clw_03" src="https://github.com/user-attachments/assets/57bd8796-5096-4d62-b6bb-c039830e5f34" />
<img width="1920" height="1080" alt="config_clw_02" src="https://github.com/user-attachments/assets/81c39907-03cb-49bf-b208-0187a53deac3" />
<img width="1920" height="1080" alt="config_clw_01" src="https://github.com/user-attachments/assets/11e760e2-0bc6-494f-8a90-9b835d54c9be" />


Enfin, on se connecte depuis le client workstation avec l'user "Clément" créé précédement.

images : 
<img width="1920" height="1080" alt="connexion_clw_02" src="https://github.com/user-attachments/assets/36eb3cb6-c06d-4f38-a9eb-eb6c70e68c0f" />
<img width="1920" height="1080" alt="connexion_clw_01" src="https://github.com/user-attachments/assets/a3989e5c-bc68-4175-b889-dd2abafac31b" />

### Domain Management


### Sources

https://pve.proxmox.com/wiki/Windows_2025_guest_best_practices
