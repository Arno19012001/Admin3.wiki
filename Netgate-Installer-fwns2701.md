### Etapes d'installation Pfsense
1.  copyright : accept
2.  Installer pfsense ----> OK
3.  Sélection de l'interface WAN : **net0**
4.  D'abord aller sur DHCP puis mettre l'adresse IP **172.31.90.27/24**, la default-gateway **172.31.90.254** et le DNS server **172.31.90.54** et appuyez sur OK
5.  Interface LAN on **skip** et puis que des enter jusqu'à la fin
6.  Cliquez sur **Reboot**
7.  Assignez **WAN à vtnet0**, **LAN à vtnet1** et **OPT1 à vtnet2**
8.  Appuyez sur **2** pour set les interfaces : choisir l'interface WAN, dire **non pour DHCP** et ensuite mettre l'adresse IP suivi du mask **172.31.90.27/24**. Ensuite mettre la **Gateway 172.31.90.254** et acceptez le fait de mettre la gateway par défaut. DHCP IPV6 ----> **non et mettre non jusqu'à la fin**.
9.  Répétez le même processus avec l'interface **LAN** mais en mettant l'adresse **172.31.80.227/24**

Nom d'utilisateur Pfsense : **admin**

### Configuration du firewall

**OPT2**
Voir pdf labo1
DHCP voir labo1

### Bridge configuration




