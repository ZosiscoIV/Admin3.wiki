# Installation pfsense

We don't talk about the installation part because is just to install _pfsense_ on the hypervisor. We just want to point out that we renamed the interfaces _LAN_ and _OPT1_ to _MGM_ and _VMNet_. We can access to the GUI of _pfsense_ with the ip `172.31.80.201`.

<img width="558" height="337" alt="image" src="https://github.com/user-attachments/assets/d92026b9-7caf-4ae2-bf09-5a47a4336ea0" />

# Configuration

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
