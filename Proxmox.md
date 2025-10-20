# Installation pfsense

We don't talk about the installation part because is just to install _pfsense_ on the hypervisor. We just want to point out that we renamed the interfaces _LAN_ and _OPT1_ to _MGM_ and _VMNet_. We can access to the GUI of _pfsense_ with the ip `172.31.80.201`.

<img width="558" height="337" alt="image" src="https://github.com/user-attachments/assets/d92026b9-7caf-4ae2-bf09-5a47a4336ea0" />

# Configuration pfsense

We created our vlan with the number 10 :

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/991b8351-bf8c-42a6-8379-ab1ceb7045ac" />

Then we add it on the interface list :

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/fdfd8943-7f18-412a-b6ec-c31101ed91d5" />

We then went in the parameter of the interface in order to configure it. We activated it then gave an ip address, here `10.1.0.254/24`

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/71152350-665c-4627-ab7b-2e0b330c0119" />

We created a rule _any/any_ for the Firewall of the interface.
The _any/any_ rule permits all traffic from any source to any destination on any port.

Then we created a rule _any/any_ for the _Firewall_ of the interface

 <img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/7afd5d90-b4b3-4e6c-bf2b-beef780884f6" />

We activated the _DHCP_ of the interface and gave a address pool from `10.1.0.50` to `10.1.0.100`

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/ebf9f350-95f3-4fa2-ad6a-3aad45af1325" />


# Installation Proxmox

On ne va pas trop tarder sur la partie installation car elle est vraiment courte et ça ne serait que du copier-coller des screenshots présent dans le labo.

Les screens ci-dessous montrent qu'on peut bel et bien se connecter au root du Proxmox et accéder au GUI via un navigateur de recherche grâce à l'ip `172.31.80.1:8006`.

<img width="1134" height="621" alt="image" src="https://github.com/user-attachments/assets/3ac792b0-8591-43fe-9964-74ce22b24845" />

<img width="1867" height="922" alt="image" src="https://github.com/user-attachments/assets/d4701881-43da-436f-8612-467a6b1c8f64" />

# Configuration Proxmox

On a configurer un _Linux bridge_ appelé _vmnets_, on a activer les VLANs et link à l'interface _stuVmNet_ :

<img width="746" height="398" alt="image" src="https://github.com/user-attachments/assets/1a7f1dc1-37d2-4be2-b135-f0c01fb65f4b" />

<img width="1470" height="471" alt="image" src="https://github.com/user-attachments/assets/597f4b3d-e1b7-4e59-bef7-a319c9430572" />

On a créer un volume _ZFS_ en _RAID1_ (mirror) :

<img width="1482" height="563" alt="image" src="https://github.com/user-attachments/assets/2f2955de-d1b4-465f-8060-6b376beb341e" />

On a ensuite télécharger une image _debian_ sur le disque local de l'_hypervisor_ pour pouvoir l'utiliser à la création d'une futur VM :

<img width="989" height="585" alt="image" src="https://github.com/user-attachments/assets/79cfd9d3-cf95-4c01-b4aa-39a02c3f31f7" />

<img width="1191" height="786" alt="image" src="https://github.com/user-attachments/assets/801387cc-bf4b-4d17-bfae-294c883170b7" />

# Validation Proxmox

On a créer un VLAN (_vmnets.10_) pour vérifier et valider notre configuration VLAN. Pour le vérifier, on a utilisé la commande :
```
ping 10.1.0.254
```
On peut voir que le ping à fonctionné avec succès :

<img width="993" height="765" alt="image" src="https://github.com/user-attachments/assets/d5b2bc99-0231-42b9-80a1-bdadda0fc8a8" />

Pour finir, on a créer une VM à partir de l'image debian télécharger plus tôt. Elle a ensuite été installer et configurer avec des paramètres par défaut sauf quelques exceptions ci-dessous :

* Disks: set the size at 8 Go and choose VirtIO Bloc as BUS/Device
* Network: disable the firewall and add the same vlan tag as the one configured in your firewall (10 for us)

<img width="1517" height="766" alt="image" src="https://github.com/user-attachments/assets/c3ae22ab-c467-46dc-b9a4-26ba9705585a" />

<img width="881" height="283" alt="image" src="https://github.com/user-attachments/assets/6fa18557-dc2c-4d96-ab93-12086d745a9b" />
