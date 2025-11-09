Before starting the lab, we'll need to make some space for the ISOs, for that, we had to remove the ZFS disks storage and then, we created a new directory to store our Windows ISO :

<img width="374" height="261" alt="image" src="https://github.com/user-attachments/assets/f32b4b0c-490d-4391-ae52-5fee4cad69cb" />

We then created 2 VMs, one server and one client,

For the server, we had to install the drivers to be able to see the disk : 

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/36a21c0f-dba3-44d9-8404-d0b4fbc94791" />

## Domain configuration

Then we were able to configure it :

<img width="291" height="347" alt="image" src="https://github.com/user-attachments/assets/545f8a2b-3ad8-43b0-b43c-26081623ea7f" />

Install driver network and add ip, we change the name srvs0101

<img width="913" height="367" alt="image" src="https://github.com/user-attachments/assets/1c5d7940-c16d-4900-aea1-f7f782494a96" />

install roles

<img width="704" height="504" alt="image" src="https://github.com/user-attachments/assets/8753c60c-d24b-416d-afd3-ccfad7df3821" />

Script setup AD

<img width="496" height="430" alt="image" src="https://github.com/user-attachments/assets/da32a46a-cbbd-4e49-a8f4-6d083f3a8e19" />

Check the installation with the commands "dcdiag" and "dcdiag /test:DNS" in the command prompt. 

<img width="1027" height="579" alt="image" src="https://github.com/user-attachments/assets/139740b6-ed0a-4f59-adbb-2831ac57f5e4" />


## Managing AD with the ADUC Console

We created our users and added them to the students group : 

<img width="868" height="787" alt="image" src="https://github.com/user-attachments/assets/e07cf57a-a8fe-4622-bd02-a53699109b9b" />


We then connected the workstation and moved it to the computer OU : 

**à faire**

And we changed the GPOs for :

- The NTP settings :

**à faire**

- The password complexity policy : 

<img width="1205" height="761" alt="image" src="https://github.com/user-attachments/assets/f036b638-8594-4643-b633-bfbd039fedca" />

- Allowing the users in the students group to use RDP connections : 

**à faire**


## Questions

### 1. What does the acronym "fsmo" stand for in this course? Briefly explain the
associated concept.

**FSMO** (*Flexible Single Master Operations*) désigne les rôles uniques attribués à certains contrôleurs de domaine pour éviter les conflits.  
Il existe **5 rôles FSMO** :

- **Schema Master** : gère les modifications du schéma de l’AD.  
- **Domain Naming Master** : gère la création et la suppression des domaines.  
- **RID Master** : distribue des identifiants uniques (RID) aux DC.  
- **PDC Emulator** : gère les mots de passe, l’heure et les GPO.  
- **Infrastructure Master** : met à jour les références entre domaines.

---

### 2. What is a GPO? What is it for?

Un **GPO** (*Group Policy Object*) est un ensemble de règles appliquées automatiquement aux utilisateurs et ordinateurs d’un domaine.  
Il sert à **centraliser la configuration** et à **uniformiser les politiques** (sécurité, NTP, RDP, mots de passe, etc.).

---

### 3. In User Groups, what is the difference between a Security Group and a Distribution Group? What are the possible scopes of a Security Group and what does each scope mean?

### Types de groupes

- **Groupe de sécurité** : permet d’**attribuer des permissions** sur les ressources.  
- **Groupe de distribution** : utilisé uniquement pour **l’envoi d’e-mails** (Exchange).

### Portées possibles des groupes de sécurité

| **Portée** | **Description** | **Utilisation typique** |
|-------------|----------------|--------------------------|
| **Local au domaine** | S’applique aux ressources du domaine local. | Donner accès à un partage réseau local. |
| **Global** | Contient des utilisateurs du même domaine. | Regrouper les utilisateurs d’un service. |
| **Universel** | Peut contenir des membres de toute la forêt. | Créer un groupe commun à plusieurs domaines. |






