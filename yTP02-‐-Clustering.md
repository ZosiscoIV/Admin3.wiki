# Objectif
Nous allons mettre en place un cluster composé de deux proxmox et migrer une VM sur le seconds proxmox.

# Configuration des environnements proxmox
## Installation d'un 2eme hyperviseur
Pour cela il suffit de suivre les même étapes d'installation du proxmox qu'au TP01 mais en changeant les IPs et le nom de l'hyperviseur. [Installation & configuration de proxmox](https://github.com/Bistouflere/Admin_r-seaux/wiki/TP01-%E2%80%90-Installations-et-d%C3%A9couvertes-proxmox#installation-de-proxmox)

## Créer des nouveaux linux bridges pour chaque proxmox
- lan connecté au `lan` (déjà le cas sur hyp1)
- san connecté au `san`
- migration connecté au `mig`

### Pour se simplifier la tâche on va créer un tableau qui contiens toutes les infos pour créer tout les bridges
- Pour chaques bridges on dois trouver les mac adresses et leurs nom d'interfaces associées. Voici comment faire : 
![image](https://github.com/user-attachments/assets/ea57c684-70f1-464c-ad7b-6484774ce629)
- Il faut faire ça pour les bridges des deux hyperviseurs, une fois toutes les infos trouvées on a un tableau complet
- Hyperviseur 1:
![image](https://github.com/user-attachments/assets/7f1c7dfd-e3a3-4383-a278-e4e36b2368f7)
- Hyperviseur 2:
![image](https://github.com/user-attachments/assets/dcddd51b-e398-4db9-9f92-c794e9dbf372)
- Grâce à ces information on peut dresser un tableau qui reprends toutes les infos nécessaires pour créer les linux bridges utiles au cluster : <br>
![Image4](https://github.com/user-attachments/assets/98e56d30-f0f3-4136-914d-6c0dce36deb1)

### Création des nouveaux bridges
- grâce au tableau un peut créer facilement les linux bridges nécessaires. Pour les créer on s'y prends comme sur cet exemple (san du 2ème hyperviseur) :
![Image2](https://github.com/user-attachments/assets/a8553306-17b7-4305-9bf6-88043e4fc334)
- on fais ceci pour le `san` connecté au `san`, le `migration` connecté au `mig` et le `lan` connecté au `lan`. Et tout ça sur les 2 hyperviseurs
- hyperviseur 1 :
![image](https://github.com/user-attachments/assets/947f8a8f-8c4b-4833-bc13-7ff0c24827d6)
- hyperviseur 2 :
![image](https://github.com/user-attachments/assets/2ee616b1-63e3-429f-aa61-acc475f777e3)

# Mise en place du cluster
## Création d'un cluster
- Sur l'hyperviseur 1 on va faire `Create Cluster`
![image](https://github.com/user-attachments/assets/9d9f30ac-cccf-49f8-82bb-6f40a301b7f2)
![image](https://github.com/user-attachments/assets/b907b823-6deb-4c72-b864-d71f5c2371d7)

## Rejoindre le cluster
- ensuite on va copier les information qui nous permeteront de rejoindre le cluster avec d'autres hyperviseurs, pour ça on clique sur notre nouveau cluster puis on copie les information permetant de le rejoindre dans ![image](https://github.com/user-attachments/assets/756bba8e-0578-4754-8a08-4e25f3e7990d)
- on va maintenant sur l'hyperviseur qu'on veut joindre au cluster dans notre cas, le 2ème hyperviseur. On va encore dans `Datacenter>Cluster` et on clique sur `Join Cluster`
![image](https://github.com/user-attachments/assets/a2574820-831c-4f53-93d6-fa7c8b02fb14)
- on rentre les information qu'on à copié, puis les autres info nécessaires et voilà on à rejoint le cluster
![image](https://github.com/user-attachments/assets/d0267d21-5ca3-497b-91da-55ca751fddea)
![image](https://github.com/user-attachments/assets/de2abcc2-98e4-4fe9-8021-0ba8e30ebc28)

# Migration 
Ce qu'on va faire maintenant, c'est migrer une machine virtuelle de l'hyperviseur 1 au 2. On a choisi de migrer VM2. Ensuite on pourra vérifier la connectivité entre VM1 dans l'hyp1 et VM2 dans l'hyp2.

## Paramètres et stockages du cluster  
- Pour ça il faut changer certains paramètres dans le cluster : 
- On mets le réseau de migration sur notre bridge de migration
![image](https://github.com/user-attachments/assets/709b3961-0e68-480c-9da9-625fba6a1534)
- On créer un disque iSCSI pour notre cluster
![image](https://github.com/user-attachments/assets/fa1851b3-8580-4e1b-958e-081fef47d3ca)
- On créer un espace de stockage LVM
![image](https://github.com/user-attachments/assets/bf73c201-41de-4774-8861-0c18afa889dd)

## Migration d'une VM
- On change le bridges des VM pour être sur le bridge `LAN` (au lieu des vmbrs)
![image](https://github.com/user-attachments/assets/e4858a49-78b7-4cd0-a2f1-19d7a8ff1869)
- On clique droit sur la VM en question et on clique sur migrer <br>
![image](https://github.com/user-attachments/assets/0abe0477-9a0e-4f76-b13f-885571657d09)
- On migre en choisisant l'hyp 2 et le nouveau stockage LVM créé juste avant
![image](https://github.com/user-attachments/assets/2ffa1227-7564-4535-8518-38a813c43227)
- migration complete
![image](https://github.com/user-attachments/assets/8292bb74-f4ef-470d-97df-1f30dfd65c3b)
![image](https://github.com/user-attachments/assets/c9f03bd6-d490-4c5d-921d-7508c9025b34)

## Tester la conectivité de la VM 1 (sur hyp1) à 2 (sur hyp2) 
- ça fonctionne
![image](https://github.com/user-attachments/assets/aaa670f8-8f54-4aec-960d-2895eec22f3f)

# Setup final
## Schéma
<img width="731" height="511" alt="AdminIII drawio (2)" src="https://github.com/user-attachments/assets/b0622902-5730-43d0-9e98-f8db17d40dd6" />

## Explications 


