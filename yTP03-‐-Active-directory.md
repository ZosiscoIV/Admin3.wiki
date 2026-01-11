# Objectif
Nous allons mettre en place un active directory sur nos hyperviseurs qui aura pour but de définir des règles sur un ensemble de machines qui seront dans un groupe `étudiants`.

# Préparation des VMs
## Modification stockage

Nous n'auront plus besoin que de la VM linux qui se charge de router donc nous pouvons supprimer les 2 autres VMs. Ensuite il nous faut un stokage qui pourra accueillir des ISO relativement volumineuses. Pour ça on commence par vider l'ancien stockage : 

- On supprime le stockage VMs dans l'espace ZFS

<details>
<summary>Images</summary>
<img alt="image" src="https://github.com/user-attachments/assets/083262ee-59b7-4c75-b3f2-02d1e51b92d5" />
<img alt="image" src="https://github.com/user-attachments/assets/d46bd795-9c55-43af-b679-5a87e6b1c152" />
</details>

- Puis on vide les Disks `/dev/vdb` et `/dev/vdc`

<details>
<summary>Images</summary>
<img alt="image" src="https://github.com/user-attachments/assets/e0d6e8bb-3453-4344-bba7-cd225010937b" />
<img alt="image" src="https://github.com/user-attachments/assets/130580ae-d5db-4b7c-b81d-387c6f24b1dc" />
<img alt="image" src="https://github.com/user-attachments/assets/22674670-6ead-4bd6-a28d-781e7ba1efd7" />
</details>

- On créer un nouveau Disk `directory` qui accueillera nos ISOs

<details>
<summary>Images</summary>
<img alt="image" src="https://github.com/user-attachments/assets/84747e68-78ea-408f-af54-c512b8cb5f37" />
<img alt="image" src="https://github.com/user-attachments/assets/502a2407-a8c4-48e1-9e88-f58a36be8dfc" />

on choisi le Filesystem : XFS car il a de meilleures performances sur les gros fichiers comme les images iso

<img alt="image" src="https://github.com/user-attachments/assets/cbeb85e6-e237-4e01-a11d-3129edb8cfea" />

puis au niveau du datacenter on modifie pour choisir un stockage de type iso uniquement et un choisi nos 2 hypervieurs
</details>

- On clique sur notre directory et on y télécharge notre ISO (`https://go.microsoft.com/fwlink/p/?LinkID=2195280&clcid=0x409&culture=en-us&country=US`) 

<details>
<summary>Images</summary>

<img alt="image" src="https://github.com/user-attachments/assets/3ea25599-ff59-4be5-a6e6-4dba46f34781" />

Note : on a aussi téléchargé une ISO de drivers qui nous sera utile plus tard (`https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtiowin.iso`)

</details>


## Installations des VMs Windows Server

Pour gérer notre active directory on aura besoin d'une VM Windows server qui fera office de domain controller et hébergera des services comme AD, DHCP, DNS. Nous aurons aussi un client, pour plus de simplicité il utilisera la même ISO que le server. Voici les manips à faire pour installer les VMs Windows server :

- On clique sur `Create VM` et on choisi notre image ISO

<details>
<summary>Images</summary>
<img alt="image" src="https://github.com/user-attachments/assets/b1eefea4-8286-4ef2-85af-ea79dcd8a9a9" />
</details>

- Puis on choisi son réseau. Dans notre cas on aura une VM qui jouera le rôle de `server` dans le VLAN 421 et une autre qui jouera le rôle de `client` dans le VLAN 422.

<details>
<summary>Images</summary>
Voici un example, erratum sur le screenshot : son nom devrait être `server`
<img alt="image" src="https://github.com/user-attachments/assets/7c6cbae5-f44d-496f-875b-d44ec51ed605" />
</details>

- On choisi ses espaces de stockages 

<details>
<summary>Images</summary>
<img alt="image" src="https://github.com/user-attachments/assets/a1bd6fcf-85f2-49ef-b466-cc2dbe067683" />
</details>

- On peut lui allouer plus d'epace disque car elle demande beaucoup de place

<details>
<summary>Images</summary>
<img alt="image" src="https://github.com/user-attachments/assets/6f8c3b01-9ad1-4df5-be98-0adee25afe41" />
</details>

- En fonction de l'utilité de notre VM on peut allouer plus de ressources. Dans notre cas étant donné les relativements faibles ressources de notre hyperviseur, nous avons décidé de séparrer les VMs stratégiquement entre nos 2 hyperviseurs pour optimiser les ressources.

| Hyperviseur | Machine                          | Rôle / Services         | Mémoire (Mo) | Processeurs |
|-------------|----------------------------------|-------------------------|--------------|-------------|
| 1           | **Server**                       | AD, DHCP, DNS, ...      | 4096         | 3           |
| 2           | **Client**                       | -                       | 2048         | 2           |
| 2           | **Linux**                        | Routage                 | 2048         | 2           |

- Pour booter la VM, si vous avez des problèmes dépliez ce menu pour voir comment faire :

<details>
<summary>Boot</summary>

Voici tout ce que vous pouvez faire pour que ça puisse booter : 

<br>

- Modifier l'ordre de bootage : dans les paramètres de la VM, dans `option > boot order`, mettre l'ISO Win Server tout en haut et potentiellement décocher le reste 

<img alt="image" src="https://github.com/user-attachments/assets/66e75889-1726-40a1-ac3b-15a817d544aa" />

- Dans `hardware` > `bios` : changer le bios pour `SeaBIOS` 

<img alt="image" src="https://github.com/user-attachments/assets/e72e29a4-07d4-46d4-b568-f1c2095b0f65" />

- Si la VM crash au démarrage, ça peut être parce que elle prends trop de ressource, alors l'hyperviseur la coupe pour libérer des ressource. Il faut alors lui allouer moins de ressources ou lui en mettre plus à disposition (libérer l'hyperviseur ou l'upgrader si possible).
</details>

- On boot la VM puis on suit le programme d'installation de Windows, on choisi `Windows standard desktop experience`

<details>
<summary>Images</summary>
<img alt="image" src="https://github.com/user-attachments/assets/3c97102e-4e3f-401a-8709-f727cc345156" />
<img alt="image" src="https://github.com/user-attachments/assets/3ccdccee-257b-452d-8f2f-b6ae5ac0aeee" />
</details>

- On ajoute les drivers pour pouvoir configurer les réseaux (`https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso`)

<details>
<summary>Ajouter les drivers</summary>

<img alt="image" src="https://github.com/user-attachments/assets/01f45519-5d53-43d5-8a80-a450b4d385cf" />
<img alt="image" src="https://github.com/user-attachments/assets/6c5fa1e5-b95a-4909-a503-995bb27ceeaf" />
</details>


# Mise en réseau des VMs et configurations de l'AD et du domaine
## Schéma
<img width="610" height="851" alt="admin-schema drawio" src="https://github.com/user-attachments/assets/479edb7b-59d3-424a-85bb-aef49c9dc071" />

Notre supernet est 10.42.0.0/16 nous avons décidé de le séparer dans un premier temps en 2 vlan /24 : 
- le vlan 421 qui à pour réseau 10.42.1.0/24 et qui contiendra les serveurs (DNS, DHCP, AD) de notre réseaux
- le vlan 422 qui à pour réseau 10.42.2.0/24 et qui contiendra les clients

Notre routeur est une simple machine linux qui à l'ip forwarding d'activé et définis 2 interfaces en 10.42.1.254 et 10.42.2.254. En plus de ça il a une interface en 172.16.0.50 qui à pour gateway 172.16.0.1 ce qui nous permet d'avoir internet. Il a une helper-address pour référencer le serveur DHCP et il a de la NAT pour gérer internet.

## Configuration du server
### Réseau
On va commencer par configurer le server car c'est lui qui fera DHCP et DNS. Voici les étapes.

- Renommer le server en "DC1" car il sera notre Domain Controller

<details>
<summary>Images</summary>
<img width="914" height="689" alt="image" src="https://github.com/user-attachments/assets/ace8004e-8234-4c1f-b6c5-d2e3ce5cf777" />
Puis redémarrer le serveur
</details>

- Configurer le bon fuseaux horaire 

<details>
<summary>Images</summary>
<img width="911" height="688" alt="image" src="https://github.com/user-attachments/assets/b8bd069a-9dea-4a71-8ea5-f8909ed0871e" />
</details>

- Configurer un adressage IP statique dans le subnet de nos VMs (voir schéma) : l'IP du server sera `10.42.1.1`, il sera dans le VLAN 421. Sa passerelle est l'IP d'une interface du linux qui fait routeur `10.42.1.254`. Son DNS sera celui par défaut (de google) `8.8.8.8` ou `1.1.1.1`

<details>
<summary>Configuration IPs</summary>
<img width="914" height="690" alt="image" src="https://github.com/user-attachments/assets/a9e644eb-c0da-49d6-81d2-1fa7868172cd" />
<img width="914" height="688" alt="image" src="https://github.com/user-attachments/assets/9645637d-f694-4f69-86d2-3572d671f85a" />

- Mettre l'IP du server, sa gateway, et son DNS.

<img width="357" height="408" alt="image" src="https://github.com/user-attachments/assets/a5784db1-6c9e-4de4-bb6b-fa10f44d0121" />

- Si tout se passe bien, une fenêtre demandera d'autoriser le PC d'être trouvables par les autres machines. Choisissez `Yes`. Si elle n'apparait pas il faut d'abord configurer proprement le routeur (linux) comme décris plus bas. Si ça ne marche toujours pas envisagez de changer le profile de connexion de public à privé grâce à `Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private` et si il y a encore des problèmes envisagez d'activer la règle du Firewall : `(Echo Request - ICMPv4-In)`

<img width="910" height="687" alt="image" src="https://github.com/user-attachments/assets/c70c7c87-9329-4825-947e-ca4bce86c4c7" />
<img width="912" height="689" alt="image" src="https://github.com/user-attachments/assets/252542b5-e7de-4916-ab3c-54810821445b" />

</details>

- Configurer les rôles et "features" que le serveur va tenir : Active Directory Domain Service, DNS, DHCP, File Sharing.

<details>
<summary>Configuration des rôles</summary>
ajouter les roles et features 
<img width="913" height="689" alt="image" src="https://github.com/user-attachments/assets/7108356d-50a3-47ad-ba67-ae885d38c6f8" />
<img width="700" height="501" alt="image" src="https://github.com/user-attachments/assets/bad6c5f7-e5e2-4588-a30a-e09224981520" />
<img width="700" height="501" alt="image" src="https://github.com/user-attachments/assets/8a921498-973e-4e32-893b-806822cc297e" />
</details>

- Nous ne pouvons pas ping google c'est qu'il y a un problème de réseau, c'est enfaite normal car nous n'avons pas encore configuré certaines choses sur le linux. 

***
Pour que les clients reçoivent leurs IP depuis le DHCP de ce server, il faut configurer des pool d'adressages. Voici la procédure.

- Tout d'abord on autorise le serveur DHCP 

<details>
<summary>Images</summary>
<img width="912" height="688" alt="image" src="https://github.com/user-attachments/assets/b315ff01-d230-41a2-a5df-991edcbd5d8e" />
<img width="913" height="686" alt="image" src="https://github.com/user-attachments/assets/fb152cc8-87b0-4f8b-99f8-58b72ab5aae6" />
</details>

- Ensuite on ouvre les configs DHCP de notre domaine

<details>
<summary>Images</summary>
<img width="912" height="685" alt="image" src="https://github.com/user-attachments/assets/2337a354-8db7-437d-bffb-d8dbd06d6fce" />
</details>

- Et on créer un nouveau `scope` ce qui correspond à un pool DHCP. On aura besoin d'un pool par VLAN, étant donné que pour le moment on a 2 VLAN, on va configurer les 2 scopes. Voici la config pour le premier scope (VLAN 421 - 10.42.1.0), les IP sont choisies en fonction de notre schéma d'adressage (voir plus haut).

<details>
<summary>Images config du scope</summary>
<img width="524" height="365" alt="image" src="https://github.com/user-attachments/assets/b968dfc5-af94-42f5-95db-eb2f0b3a9722" />
<img width="461" height="381" alt="image" src="https://github.com/user-attachments/assets/592e314f-67b1-45da-ba2f-6eef29bf062a" />
<img width="463" height="382" alt="image" src="https://github.com/user-attachments/assets/dc2f71ad-b006-4e86-8687-707fcda5255c" />
<img width="461" height="380" alt="image" src="https://github.com/user-attachments/assets/c55f69eb-773c-4413-ae90-edd91230aba4" />
</details>

- On fait la même chose pour le VLAN 422 (10.42.2.0) et notre DHCP est prêt.

<details>
<summary>Images</summary>
<img width="527" height="364" alt="image" src="https://github.com/user-attachments/assets/1ca11e8d-4e16-4703-b421-e73cba21d264" />
</details>


### Configuration de l'AD

Nous allons maintenant configurer l'active directory pour pouvoir l'utiliser plus tard. Voici les étapes.

- Pour déployer et configurer le type de déploiement de l'AD on clique sur `Promote this server to a domain controller`

<details>
<summary>Image</summary>
<img width="915" height="687" alt="image" src="https://github.com/user-attachments/assets/38d6d467-c2e9-4d9f-82cf-e856569cfeb7" />
</details>

- Etant donné qu'on a pas encore de forêt existante, on en créer une. On choisi le FQDN `stu42.lab`

<details>
<summary>Image</summary>
<img width="677" height="502" alt="image" src="https://github.com/user-attachments/assets/18b90f26-974a-4a3d-8791-e86e72fb7ee8" />
</details>

- On choisi le niveau fonctionnel le plus haut, on choisi un password qu'on garde de coté et on laisse le reste coché

<details>
<summary>Image</summary>
<img width="679" height="500" alt="image" src="https://github.com/user-attachments/assets/87520a8b-fd8b-41b3-a317-54f74452af9c" />
</details>

- Le reste des configs peut être laissé par défaut, on installe le tout.

<details>
<summary>Image</summary>
<img width="678" height="500" alt="image" src="https://github.com/user-attachments/assets/77710239-d935-45ec-8662-55bd359b46e4" />
</details>

- On peut vérifier l'installation avec la commande `dcdiag`

<details>
<summary>Image</summary>
<img width="873" height="622" alt="image" src="https://github.com/user-attachments/assets/4bf9a477-1b8d-4ba9-a0fe-c55b27426516" />
</details>

- Et avec la commande `dcdiag /test:DNS` 

<details>
<summary>Image</summary>
<img width="873" height="619" alt="image" src="https://github.com/user-attachments/assets/9b8097b6-0c7d-4ad5-8c4b-43dc78d6b6fd" />
</details>

- Les tests passent


## Configuration du linux (routage)

Dans le TP précédent nous avions testé le routage en mettant des IPs en 192.168.0.0, mais maintenant nous allons changer ces IPs pour respecter notre supernet 10.42.0.0/16 comme expliqué sur le schéma. Voici les étapes de configurations.

- Modifier les IPs des interfaces

<details>
<summary>Images</summary>
<img alt="image" src="https://github.com/user-attachments/assets/f8469155-5bb2-4b0a-8595-cdc50bebc467" />
Pour savoir comment changer les configs, se référer au TP01.
</details>

- Etant donnée que notre DHCP sera le server 10.42.1.1, pour que les appareils du réseau puisse savoir où chercher leurs adresse depuis n'importe quel vlan, il faut configurer un DHCP helper adresse pour que le linux route vers le server DHCP. Sur linux on peut installer un helper-address via `apt install dhcp-helper`

<details>
<summary>Helper address config</summary>
<img width="364" height="58" alt="image" src="https://github.com/user-attachments/assets/917cb185-8c82-49c0-8b62-c8602988c9fe" />

- Puis on ajoute l'IP du server DHCP ici `nano /etc/default/dhcp-helper`

<img width="1097" height="812" alt="image" src="https://github.com/user-attachments/assets/2e041201-ddb9-41cb-9ac1-1bc299bf4528" />
<img width="977" height="246" alt="image" src="https://github.com/user-attachments/assets/da8de646-b63e-49e8-874e-903f6a2882f9" />
</details>

- Aussi, étant donné que le routeur s'occupe de répandre internet, pour que les appareils du réseaux puisse y avoir accès à travers n'importe quel VLAN, il faut faire de la NAT. Pour ça on va installer iptables sur le linux avec `apt install iptables` puis on va ajouter des règles iptables pour nos 2 réseaux (10.42.1.0 et 10.42.2.0). 

<details>
<summary>Iptables</summary>

<img width="1026" height="820" alt="image" src="https://github.com/user-attachments/assets/5623e98d-3362-47db-a0f7-b9f5fee4dd3a" />

</details>


## Configuration du client
Si les configs du server DHCP et du linux on bien été faites, notre client peut donc bien reçevoir son IP (dans le bon vlan), sa gateway, son domaine et son DNS. 

<details>
<summary>Adresses reçues via DHCP</summary>

- On peut vérifier que le client a bien reçu son IP grâce à la commande `ipconfig /all` et qu'il peut ping notre serveur.

<img width="914" height="690" alt="image" src="https://github.com/user-attachments/assets/0de84221-df7b-45c0-b7b8-0331bb7dd236" />

Tout est bon.
</details>



# AD : mise en place et premières manips 
## Gestion de l’AD avec la console ADUC
Nous allons gérer notre AD avec la console Active Directory Users and Computers (ADUC). 
- Dans un premier temps on va créer des Organisation Units (OU)
- Ensuite on va y créer notre premier User et notre premier Groupe 
- Puis on va configurer le server AD au client et essayer de se connecter au user de l'AD depuis le client
<br>
Voici comment ouvrir la console ADUC :

<details>
<summary>Images</summary>
<img width="912" height="689" alt="image" src="https://github.com/user-attachments/assets/1ca76b27-96bd-41d7-bc59-acfaf7a7f55f" />
</details>

### Création des OU
- Dans notre domaine on fait 3 OU de noms `utilisateurs`, `groupes` et `ordinateurs`. Pour ça voici les manips.

<details>
<summary>Images</summary>
<img width="673" height="476" alt="image" src="https://github.com/user-attachments/assets/60d89437-8463-48fc-9688-c4f773f3ddb1" />
<img width="674" height="475" alt="image" src="https://github.com/user-attachments/assets/053327b2-8f6c-4d97-bbc0-7ab4cd54475c" />
</details>


### Création d'un utilisateur et d'un groupe
On va créer un utilisateur, un groupe et on va ajouter l'utilisateur au groupe.

- création de l'utilisateur : click droit sur notre OU `utilisateurs` New Objet - user

<details>
<summary>Images</summary>
<img width="672" height="474" alt="image" src="https://github.com/user-attachments/assets/4285fd3f-cf40-46d5-959f-cf8ccbe6d71c" />
<img width="670" height="476" alt="image" src="https://github.com/user-attachments/assets/54effb0b-69fd-4fae-9ad8-d6db408fee2d" />
</details>

- création du groupe : click droit sur notre OU `groupes` New Objet - group

<details>
<summary>Images</summary>
<img width="914" height="690" alt="image" src="https://github.com/user-attachments/assets/2fd4adcd-4d36-4b12-9625-c8ad6817d853" />
</details>

- ajout de l'utilisateur au groupe : click droit sur notre utilisateur dans l'OU `utilisateurs` puis Add to a group puis on indique le nom du groupe qu'on à créé dans `groupes`

<details>
<summary>Images</summary>
<img width="673" height="473" alt="image" src="https://github.com/user-attachments/assets/01601ec1-81c0-4e19-8e17-78c868737a76" />
<img width="913" height="689" alt="image" src="https://github.com/user-attachments/assets/70cb26d6-01f6-4b74-83f7-175f815ed070" />
</details>

### Connexion à l'utilisateur depuis le client
Maintenant qu'un utilisateur est créé dans l'OU du server, ou va essayer de s'y connecter depuis le client. 

- On modifier le nom du client et on le rend membre de notre domaine `stu42.lab`

<details>
<summary>Images</summary>
<img width="912" height="685" alt="image" src="https://github.com/user-attachments/assets/55146d99-70e7-410d-bd43-86be692e46ec" />

- mettre les identifiants qu'on à choisi lors de la création de l'utilisateur

<img width="700" height="681" alt="image" src="https://github.com/user-attachments/assets/0b0ef74f-4607-4b17-ab59-faae8a0a606e" />
<img width="908" height="691" alt="image" src="https://github.com/user-attachments/assets/4f32a88e-ceda-4df3-a406-2c4574313da5" />
</details>

- Maintenant on peut redémarrer et tenter de s'y connecter sur l'écran de démarrage

<details>
<summary>Images</summary>
- mettre les identifiants qu'on à choisi lors de la création de l'utilisateur
<img width="912" height="685" alt="image" src="https://github.com/user-attachments/assets/7f3d42c4-0009-48d9-bc36-234d99250af0" />
<img width="911" height="687" alt="image" src="https://github.com/user-attachments/assets/6e3356e5-ac41-4f6f-81b5-e783ddf6b59a" />
- ça fonctionne
</details>

- sur notre server dans `Computers` on retrouve notre machine (le client) qui s'y est connecté. On peut le déplacer dans le bon OU `odrinateurs` en faisant click droit dessu

<details>
<summary>Images</summary>
<img width="911" height="682" alt="image" src="https://github.com/user-attachments/assets/fb61f5a4-e72c-4850-8865-7d1d561d628d" />
</details>

## Gestion de l’AD avec la console GPO (Group Policy Object)
Nous allons configurer une politique (des règles) qui sera appliquée sur tous les élèves. Voici de quoi sera composée notre politique : activation des paramètres NTP, politique de complexité de mots de passe, autorisation de la connexion RDP.

- Voici comment accéder à la console GPM (management)

<details>
<summary>Images</summary>
<img width="915" height="687" alt="image" src="https://github.com/user-attachments/assets/84af9dd0-2072-4fc7-a2ee-1ad6c4efd5b8" />
</details>

### Création de la GPO `étudiants`
- Pour créer la GPO il faut aller dans `Forest` > `Domains` > `stu42.lab` > click droit sur `GPO` > `New GPO` et le nommer.

<details>
<summary>Images</summary>
<img width="913" height="687" alt="image" src="https://github.com/user-attachments/assets/d4f545a0-9579-431e-862e-c97ea1962af0" />
</details>


### Configuration des "politiques" pour le GPO (NTP, complexité MPD, RDP)

- Pour configurer les politiques on fait click droit sur notre politique `étudiant` puis on fait `edit`

<details>
<summary>Images</summary>
<img width="912" height="689" alt="image" src="https://github.com/user-attachments/assets/bc0d63ba-09cf-482a-a8e3-9125eaef5445" />
</details>

- Pour activer NTP on va dans `Policies > Administrative Templates > System > Windows Time Service` > click sur `Time Providers` puis sur `Configure Windows NTP Client` et on l'active en cliquant sur `enable`.

<details>
<summary>Images</summary>
<img width="743" height="518" alt="image" src="https://github.com/user-attachments/assets/f68f283c-2f69-4249-aea3-b15f2c09e92c" />
<img width="613" height="570" alt="image" src="https://github.com/user-attachments/assets/715d8feb-b384-4a41-9fd8-5a25ce12ad77" />
</details>

- Pour activer la politique de complexité de mot de passe on va dans `Policies > Windows Settings > Security Settings > click sur Password Policy` puis sur `Password must meet complexity requirements` et on l'active en cliquant sur `Define this policy setting: enable`.

<details>
<summary>Images</summary>
<img width="743" height="505" alt="image" src="https://github.com/user-attachments/assets/1f1b22f1-ed0d-4084-942d-4fd879a4832d" />
<img width="745" height="502" alt="image" src="https://github.com/user-attachments/assets/28104cf9-d923-43a1-9a80-47ea43b0014e" />
</details>

- Pour activer la connexion à bureau distante (RDP) on va dans `Policies > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections` on click sur `Allow users to connect remotely ...` puis `enable`

<details>
<summary>Images</summary>
<img width="914" height="689" alt="image" src="https://github.com/user-attachments/assets/5436410b-9b3b-4175-82ef-bb5be3ed74ab" />
<img width="913" height="695" alt="image" src="https://github.com/user-attachments/assets/d84d9c3e-0309-4d2c-abcb-981fb38aee9a" />
</details>


### Ajout de la GPO à notre group
Maintenant que notre GPO est prête, on peut l'assigner à notre OU `groupe` qui contient tout les utilisateurs élèves (pour le moment il n'y en a qu'un pour tester).

- on retrouve notre `groupe` qui se situe dans `Forest > Domains > stu42.lab > groupe` click droit `Link an Existing GPO`. Puis on choisi la GPO qu'on à créé (`Etudiants policies`)

<details>
<summary>Images</summary>
<img width="673" height="476" alt="image" src="https://github.com/user-attachments/assets/ba3cd9cd-18a0-4bf4-b449-cd8c2534e0c1" />
</details>

- on va sur notre GPO et on ajoute une sécurité qui dis que notre GPO s'applique uniquement sur les users `etudiants` (on supprime `Authentificated Users` pour ne garde que nos étudiants) 

<details>
<summary>Images</summary>
<img width="673" height="472" alt="image" src="https://github.com/user-attachments/assets/f113f22e-bdf3-44b9-83dc-06f0e153a625" />
<img width="912" height="689" alt="image" src="https://github.com/user-attachments/assets/1a890852-20be-4b82-96a1-a65b81911f82" />
<img width="670" height="475" alt="image" src="https://github.com/user-attachments/assets/037a77bf-ff38-45c3-a28e-e9263dab3b2b" />
</details>

***
Maintenant on va pouvoir tester si notre client qui est un `etudiant` dans le groupe étudiants bénéficie bien de notre politique. Pour ça on va tenter un connexion RDP vers le server.

- Sur le server : activer remote desktop dans Settings > Remote Desktop

<details>
<summary>Images</summary>
<img width="911" height="691" alt="image" src="https://github.com/user-attachments/assets/cf082da7-2997-4320-9127-065a0c6a3687" />
<img width="907" height="686" alt="image" src="https://github.com/user-attachments/assets/6c60212f-f5ec-4c87-b25d-1d3bac91cc96" />
Noter l'adresse de conexion.
</details>

- Sur le client : lancer une conexion RDP vers le server

<details>
<summary>Images</summary>
<img width="913" height="690" alt="image" src="https://github.com/user-attachments/assets/ed0ed994-c61b-4f74-a896-8a65c4a5701c" />
<img alt="image" src="https://github.com/user-attachments/assets/0d3aece6-9cef-4c16-afc1-80fd1f3d1177" />

La connexion fonctionne
</details>


# Questions
## A quoi correspond l’acronyme “fsmo” dans le cadre de ce cours ? 
Dans un domaine ou une forêt Active Directory, certaines tâches critiques ne peuvent pas être répliquées sur tous les Domain Controller (DC).
Pour éviter des conflits, le rôle de maître d'opération (ancien terme - "rôle fsmo") est confiés à un seul DC à la fois (rôle unique).

Il y a cinq rôles de maîtres d’opérations au total. Deux rôles sont uniques pour toute la forêt :

- Schema Master → contrôle les modifications du schéma AD (ajout de nouveaux attributs, classes, etc.).
- Domain Naming Master → gère l’ajout/suppression de domaines dans la forêt.

<br>

Trois rôles sont spécifique aux domaines :

- RID Master → attribue des blocs d’identifiants (RID) aux DC pour générer des SID uniques.
- PDC Emulator → émule un contrôleur principal (PDC) : gestion des mots de passe, synchronisation horaire, compatibilité avec anciens systèmes.
- Infrastructure Master → met à jour les références d’objets entre domaines.


## Qu’est-ce qu’une GPO? A quoi ça sert?
### C'est quoi ?

Une GPO (Group Policy Object) est un ensemble de règles de configuration appliquées aux utilisateurs et/ou aux ordinateurs d’un domaine AD.

### À quoi ça sert ?

- Configurer automatiquement des paramètres systèmes (ex : activer des paramètres NTP, autoriser une connexion RDP, fonds d’écran).
- Définir des règles de sécurité (ex : politique de complexité de mots de passe, verrouillage automatique après 10 min).
- Déployer des logiciels ou scripts au démarrage/session.

Les GPO permettent donc à l’administrateur d’uniformiser et sécuriser les postes clients sans passer machine par machine.

## Dans les User Groups, quelle est la différence entre un Security Group et un Distribution Group? Quels sont les scopes possible d’un Security Group et à quoi correspond chaque scope?

### User Groups : Security Group vs Distribution Group

Un Security Group sert à gérer les permissions et accès aux ressources (fichiers, dossiers, imprimantes, applications, etc.). Exemple : un groupe "étudiants" a l’accès en lecture seule au dossier "Examen".

Distribution Group sert uniquement pour la messagerie (ex. via Exchange), il est utilisé pour envoyer un email à plusieurs utilisateurs en même temps. Il n'est pas utilisable pour attribuer des permissions sur des ressources.

La différence principale est donc qu’un Security Group gère les droits d’accès, tandis qu’un Distribution Group sert uniquement à la communication.

### Scopes d’un Security Group

Il existe 3 scopes (portées) principales :

- Domain Local : utilisé pour attribuer des permissions sur des ressources du domaine local uniquement. Exemple : donner accès à un dossier partagé dans le domaine.

- Global : sert à regrouper des utilisateurs d’un même domaine, il peut être utilisé pour donner accès à des ressources dans n’importe quel domaine de la forêt.

- Universal : sert à regrouper des utilisateurs, groupes ou ordinateurs de plusieurs domaines de la forêt AD. C'est très pratique dans de grands environnements multi-domaines mais son utilisation entraîne plus de réplications car il dépend du Global Catalog.
