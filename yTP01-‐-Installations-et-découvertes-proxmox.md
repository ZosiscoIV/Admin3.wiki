# Objectif
Nous allons installer et configurer un environnement complet proxmox et allons créer des VM et leur permettre de communiquer entre elles. 
<br> Note : les ip qu'on utilise correspondent à notre infra 

# Installation de proxmox

Dans un premier temps il faut installer proxmox, pour ce faire on commence par se connecter à l'adresse suivante : https://hyp-01.lssystem.be
Une fois à cette adresse, on s'identifie, et on ouvre la console de la seule VM disponible.
Nous avons privilégié l'installation avec GUI ("Install Proxmox VE (Graphical)), les configurations à appliquer sont : 
- sélectionner le disque de 8Go
- configurer une IP (ici 172.16.0.42/24)
- configurer la passerelle (ici 172.16.0.1)
- configurer le DNS (ici 1.1.1.1)
- renseigner le FQDN (ici hyp-stu-421.ephec.lab)
- choisir l'interface connectée au bridge lan (ici net0)
Nous pouvons finaliser l'installation de proxmox.

# Mise en place de l'hyperviseur
## Conexion
Une fois que proxmox est correctement installé, on peut s'y connecter à distance via le remote dekstop,
l'adresse à laquelle se connecter est "193.190.65.82:33894".

## Mise en place d'un linux bridge
Quand on arrive sur l'environnement proxmox, on sélectionne notre hyp-stu-421, puis on créer un linux bridge qui permettra de faire la communication entre nos VMs : 
`-> Network` `-> Create` `-> Linux Bridge`
<br>On le nomme lan, on coche `VLAN aware`, et on le lie avec son interface physique (ici `enp6s21`) puis on applique les changements.

## Mise en place d'un volume de stockage
Pour pouvoir créer nos VMs on va créer un volume et y télécharger l'image de nos futures VMs : 

Toujours dans l'hyp-sty-421 : 
`-> Disks / ZFS` `-> Create: ZFS`
<br> On nomme ce volume (ici VMs), on choisi Raid Level : Mirror et on sélectionne les deux disques disponibles.

Une fois ces volumes créés on va y ajouter une image linux pour installer nos VMs, dans le stockage local (nommé local) : 
`-> Iso Images`
`-> URL : "https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-12.7.0-amd64-netinst.iso"`
`-> Query URL`
`-> Download`
<br> 
Voilà notre hyperviseur est prêt à accueillir nos VMs

# Installation des VMs
Voici la procédure d'installation des VMs :
- Cliquer sur create VM
- Nommer la vm [next]
- ISO image: debian-12.7.0-amd64-netinst.iso [next]
- [next] jsuqu'à memory, alouer plus de mémoire [next]
- Dans Network, bridge: connecter au réseau vmbr correspondant
- [finish]
- Suivre les étapes de configuration debian 12
- Mettre cette ip
![image](https://github.com/user-attachments/assets/dbe7748f-7f0a-4195-bd4b-9d5f9cc40a01)
- choisir un mirroir debian
![image](https://github.com/user-attachments/assets/9ae0e3e9-3a46-40a2-90e4-680e0c3e94af)
- confirmer le reste. Et voilà la première vm est installée
![image](https://github.com/user-attachments/assets/d46de368-970f-4f21-b461-7892ec5d4428)

# Configuration réseau des VMs
## Schéma
![VMinProxmox](https://github.com/user-attachments/assets/f082f496-49a2-4257-872c-78a64fa59616)

## Explication du schéma 
Nous allons mettre en place un petit réseau composé de 3 VMs :
- VM1 est dans le VLAN 421
- VM2 est dans le VLAN 422
- VM3 fait office de "routeur", il a une interface liée au VLAN 421 et une interface liée au VLAN 422. En plus de cela il sera relié à internet.

<br>Pour configurer tout cela en respectant le schéma d'adressage plus haut voici ce qu'il faut faire sur chaque VMs :

- modifier le fichier `/etc/network/interfaces` pour créer autant de carte réseaux que besoin et leurs configurer une IP
- si besoin, leurs configurer un passerelle par défaut : `ip route add default via <ip>`
- connecter chaque interfaces au bon virtual bridge. 

## VM1
- carte réseau : 192.168.1.1/24 connectée au bridge `lan` sur le VLAN 421
- gateway : ip route add default via 192.168.1.254

## VM2
- carte réseau : 192.168.2.1/24 connectée au bridge `lan` sur le VLAN 422
- gateway : ip route add default via 192.168.2.254

## VM3
- carte réseau 1 : 192.168.1.254/24 connectée au bridge `lan` sur le VLAN 421
- carte réseau 2 : 192.168.2.254/24 connectée au bridge `lan` sur le VLAN 422
- carte réseau 3 : 172.16.0.50/24 connectée au bridge `vmbr0` (internet)
- gateway : ip route add default via 172.16.0.1
- activer le routage : `vi /etc/sysctl.conf` -> décommenter cette ligne `#net.ipv4.ip_forward=1` -> `sysctl -p`

## Résultat 
Et voilà maintenant notre VM1 peut ping VM2 et cela passe par VM3.
