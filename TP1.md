# Installation

On ne va pas trop tarder sur la partie installation mais c'est juste pour préciser qu'on a bien rename les interfaces _LAN_ et _OPT1_ en _MGM_ et _VMNet_.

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

\*Par contre, j'arrive pas à comprendre de quel IP il parle avec son _management IP_ donc j'ai pas sû vérifier les points si dessous. Si vous savez y regarder please

Your configuration is most likely good if :

- You can reach your management IP from the jump server
- You have access to the internet on your proxmox. You can, for instance connect through ssh
  on your server and try to ping www.google.com
- The vlan configuration will be validated later
  On a ensuite créer une règle _any/any_ pour le Firewall de l'interface.

 <img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/7afd5d90-b4b3-4e6c-bf2b-beef780884f6" />

We activated the _DHCP_ of the interface and gave a address pool from `10.1.0.50` to `10.1.0.100`

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/ebf9f350-95f3-4fa2-ad6a-3aad45af1325" />

IL ME HANTE !!! 0_0

HE HAUNTs ME !!! 0_0

<img width="1500" height="1001" alt="image" src="https://github.com/user-attachments/assets/dec9f9f8-9067-42ac-84b9-bf90c019e15d" />
