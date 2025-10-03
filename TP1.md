# Installation

On ne va pas trop tarder sur la partie installation mais c'est juste pour préciser qu'on a bien rename les interfaces _LAN_ et _OPT1_ en _MGM_ et _VMNet_.

<img width="558" height="337" alt="image" src="https://github.com/user-attachments/assets/d92026b9-7caf-4ae2-bf09-5a47a4336ea0" />

# Configuration

On a créer dans notre cas le vlan 10 :

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/991b8351-bf8c-42a6-8379-ab1ceb7045ac" />

Qu'on a par la suite ajouter à la liste des interfaces :

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/fdfd8943-7f18-412a-b6ec-c31101ed91d5" />

On a ensuite été dans les paramètres de l'interface pour la configurer. On l'a activé puis donné une adresse ip, ici `10.1.0.254/24`

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/71152350-665c-4627-ab7b-2e0b330c0119" />

On a ensuite créer une règle _any/any_ pour le Firewall de l'interface.

Par contre, j'arrive pas à comprendre de quel IP il parle avec son _management IP_ donc j'ai pas sû vérifier les points si dessous. Si vous savez y regarder please

Your configuration is most likely good if
• You can reach your management IP from the jump server
• You have access to the internet on your proxmox. You can, for instance connect through ssh
on your server and try to ping www.google.com
• The vlan configuration will be validated later 

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/7afd5d90-b4b3-4e6c-bf2b-beef780884f6" />

On a été activé le _DHCP_ de l'interface et donné un pool d'adresse de `10.1.0.50` à `10.1.0.100` :

<img width="750" height="350" alt="image" src="https://github.com/user-attachments/assets/ebf9f350-95f3-4fa2-ad6a-3aad45af1325" />

IL ME HANTE !!! 0_0

<img width="1500" height="1001" alt="image" src="https://github.com/user-attachments/assets/dec9f9f8-9067-42ac-84b9-bf90c019e15d" />

