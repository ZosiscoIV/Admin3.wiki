Before starting the lab, we'll need to make some space for the ISOs, for that, we had to remove the ZFS disks storage and then, we created a new directory to store our Windows ISO :

<img width="374" height="261" alt="image" src="https://github.com/user-attachments/assets/f32b4b0c-490d-4391-ae52-5fee4cad69cb" />

## Installation Windows

We then created 2 VMs, one server and one client,

For the server, we had to install the drivers to be able to see the disk : 

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/36a21c0f-dba3-44d9-8404-d0b4fbc94791" />

## Domain configuration

Then we were able to configure it :

<img width="291" height="347" alt="image" src="https://github.com/user-attachments/assets/545f8a2b-3ad8-43b0-b43c-26081623ea7f" />

Install driver network and add ip for the ethernet. We change the name to srvs0101 too:

<img width="913" height="367" alt="image" src="https://github.com/user-attachments/assets/1c5d7940-c16d-4900-aea1-f7f782494a96" />

After, we install the Active Directory Domain Service, DHCP, DNS and File Sharing :

<img width="704" height="504" alt="image" src="https://github.com/user-attachments/assets/8753c60c-d24b-416d-afd3-ccfad7df3821" />

This is the script to create our Active Directory Domain Service with our settings :

<img width="496" height="430" alt="image" src="https://github.com/user-attachments/assets/da32a46a-cbbd-4e49-a8f4-6d083f3a8e19" />

```
Import-Module ADDSDeployment
Install-ADDSForest `
-CreateDnsDelegation:$false `
-DatabasePath "C:\WINDOWS\NTDS" `
-DomainMode "Win2025" `
-DomainName "nathan.lab" `
-DomainNetbiosName "NATHAN" `
-ForestMode "Win2025" `
-InstallDns:$true `
-LogPath "C:\WINDOWS\NTDS" `
-NoRebootOnCompletion:$false `
-SysvolPath "C:\WINDOWS\SYSVOL" `
-Force:$true
```

Check the installation with the commands "dcdiag" and "dcdiag /test:DNS" in the command prompt. 

<img width="1027" height="579" alt="image" src="https://github.com/user-attachments/assets/139740b6-ed0a-4f59-adbb-2831ac57f5e4" />


## Managing AD with the ADUC Console

We created our users and added them to the students group : 

<img width="750" height="550" alt="image" src="https://github.com/user-attachments/assets/e07cf57a-a8fe-4622-bd02-a53699109b9b" />

We then connected the workstation and moved it to the computer OU : 

<img width="318" height="167" alt="image" src="https://github.com/user-attachments/assets/eed8b948-afb5-4421-b6ca-f8745eeb210f" />

We can see here the users is able to see the OU :

<img width="618" height="361" alt="image" src="https://github.com/user-attachments/assets/b5a24cca-189e-4739-ac40-99bc729c2540" />

And we changed the GPOs for :

- The NTP settings :

<img width="1267" height="635" alt="image" src="https://github.com/user-attachments/assets/9651c870-f5c9-40c7-afcf-220e78776876" />

- The password complexity policy : 

<img width="750" height="450" alt="image" src="https://github.com/user-attachments/assets/f036b638-8594-4643-b633-bfbd039fedca" />

- Allowing the users in the students group to use RDP connections : 

<img width="750" height="450" alt="image" src="https://github.com/user-attachments/assets/99551535-b069-4349-a043-8fc8ae1978f3" />


## Questions

### 1. What does the acronym "FSMO" stand for in this course? Briefly explain the associated concept.

**FSMO** (*Flexible Single Master Operations*) refers to unique roles assigned to specific domain controllers to avoid conflicts.  
There are **5 FSMO roles**:

- **Schema Master**: manages changes to the Active Directory schema.  
- **Domain Naming Master**: manages the creation and deletion of domains.  
- **RID Master**: distributes unique identifier pools (RIDs) to domain controllers.  
- **PDC Emulator**: manages passwords, time synchronization, and GPOs.  
- **Infrastructure Master**: updates cross-domain references.

---

### 2. What is a GPO? What is it for?

A **GPO** (*Group Policy Object*) is a set of rules automatically applied to users and computers within a domain.  
It is used to **centralize configuration** and **standardize policies** (security, NTP, RDP, password complexity, etc.).

---

### 3. In User Groups, what is the difference between a Security Group and a Distribution Group? What are the possible scopes of a Security Group and what does each scope mean?

_**Types of Groups**_

- **Security Group**: used to **assign permissions** to access resources.  
- **Distribution Group**: used only for **sending emails** (Exchange).

_**Possible Scopes of Security Groups**_

| **Scope** | **Description** | **Typical Use** |
|------------|----------------|-----------------|
| **Domain Local** | Applies to resources within the local domain. | Grant access to a shared network folder. |
| **Global** | Contains users from the same domain. | Group users by department or team. |
| **Universal** | Can include members from any domain in the forest. | Create a group common to multiple domains. |







