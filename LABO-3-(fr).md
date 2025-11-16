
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
### Sources

https://pve.proxmox.com/wiki/Windows_2025_guest_best_practices

