# Authors

| firstname | Name  | Pseudo GitHub |
| :----------: | :-------------: | :-----------------: |
| Cyril | Lamand | Crocrodile03 |
| Antoine | Bontems | ZosiscoIV |
| Nathan | Lemaire | Akanaifu |
| Alexis | Demarcq | Saint-Patic |

# Infrastructure

## Network diagram

<img width="888" height="536" alt="image" src="https://github.com/user-attachments/assets/2a1e1bc3-ae46-4ebd-b1c5-b36b9a5a3ca4" />

## Adressing

### fwns0101

| Name | IPv4 | MAC address |
|-----------|-----------|-----------|
| stuMgm | 172.31.80.201 | BC:24:11:3C:7F:F4 |
| stuWan | 172.31.90.1 | BC:24:11:D4:F7:F0 |
| stuVmNet | / | BC:24:11:DE:9A:62 |
| vmnets.10 | 10.1.0.254 | BC:24:11:DE:9A:62 |

### hyps0101

| Name | IPv4 | MAC address |
|-----------|-----------|-----------|
| stuMgm | 172.31.80.1 | BC:24:11:05:44:E1 |
| stuMig | / | BC:24:11:B5:EA:66 |
| stuVmNet | / | BC:24:11:8D:9C:A4 |
| vmnets.10 | 10.1.0.253 | BC:24:11:8D:9C:A4 |
| stuSan | / | BC:24:11:DE:9A:62 |

## What is in place

* A **PfSense firewall** acting as a router between several subnets:

  * **WAN** → Internet connection (172.31.90.1/24)
  * **MGM (management)** → management network (172.31.80.201/24)
  * **VMNet** → internal network for virtual machines
  * A **VLAN GID0** is created on VMNet (10.1.0.0/24) to connect the VMs to the Internet.
  * A **DHCP server** and an **“allow any/any” firewall rule** are configured on this VLAN.

* A **Proxmox VE hypervisor** installed with a graphical interface:

  * IP address: 172.31.80.1/24
  * A **network bridge (vmnets)** is created to connect the VMs.
  * **VLANs** are enabled on this bridge.
  * A **ZFS RAID 1 storage** is configured.

* A **Debian virtual machine** is deployed on Proxmox:

  * Connected to **VLAN 10**.
  * Has **Internet access** through the PfSense firewall.

* The entire setup is managed remotely via an **RDP jump server**, and will later host:

  * A **Windows domain controller**,
  * A **client workstation**,
  * Optionally, a **monitoring machine**.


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

We wont't explain to much the installation part because it is a small part and there will be only copy-paste of screenshot from the labo.

The screens below show that we can be connected to the _root_ of the Proxmox and gain access to the GUI thanks to a browser with the _ip_ `172.31.80.1:8006`.

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/3ac792b0-8591-43fe-9964-74ce22b24845" />

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/d4701881-43da-436f-8612-467a6b1c8f64" />

# Configuration Proxmox

We have configured a _Linux bridge_ called _vmnets_. We activited the VLANs and link to the interface _stuVmNet_ :

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/1a7f1dc1-37d2-4be2-b135-f0c01fb65f4b" />

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/597f4b3d-e1b7-4e59-bef7-a319c9430572" />

We created a volume _ZFS_ in _RAID1_ (mirror) :

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/2f2955de-d1b4-465f-8060-6b376beb341e" />

Then, we downloaded the image _debian_ on the local disk of the _hypervisor_ to use it for the creation of the futur VM :

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/79cfd9d3-cf95-4c01-b4aa-39a02c3f31f7" />

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/801387cc-bf4b-4d17-bfae-294c883170b7" />

# Validation Proxmox

We created a VLAN (_vmnets.10_) to verify and validate our configuration VLAN. To verificate, we used the command :

```
ping 10.1.0.253
```

We can see that the ping succesed :

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/ce52bdec-1d04-49bf-946f-b514efce6c99" />

Finally, we created a VM from the image _debian_ downloaded earlier. The image has been installed and configured with the default parameters except for the following point :

- Disks: set the size at 8 Go and choose VirtIO Bloc as BUS/Device
- Network: disable the firewall and add the same vlan tag as the one configured in your firewall (10 for us)

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/c3ae22ab-c467-46dc-b9a4-26ba9705585a" />

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/6fa18557-dc2c-4d96-ab93-12086d745a9b" />
