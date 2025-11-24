# Laboratory

## Prerequisite

## Schema Master


When the DC with the Schema Master role is down, it's impossible to create, change or delete attributes, the AD is still fonctionnal but you can't change the schema.

Only the Schema Master allows changes to the schema because it's unique in the forest.


## Domain Naming Master


When the DC with the Domain Naming Master role is down, it's impossible to add a new domain to the forest.

Only the Domain Naming Master can validate the addition of a new domain to the forest


## RID Master

When the DC with the RID Master role is down, it's still possible to create new objects until the RID pool of the DC is empty, then it's not possible anymore.

Other DC can't get more RID without the RID Master, they need an RID to create a new object and when their RID pool is empty, they can't create new objects anymore. They need to ask more RID to the RID Master, which can't provide them any since it's down.

## PDC Emulator

When the DC with the PDC Emulator role is down, it can't replicate password changes amongst the different DC, it can't check when there is a failed login and cannot manage account locking anymore.

It's also the DC in charge to get the time from an external source.


## Infrastructure Master

When the DC with the Infrastructure Master role is down, changing a user from a domain A to a domain B would result in an "unknow user".

The Infrastructure Master is responsible of the inter-domain synchronisation of SID/Domain Name, without it, you can't see what has been added from another domain correctly.



## Failover

Check the Deliverables section.

# Questions

## 1. What are the impacts of each FSMO role crashing?

See above in each section. ^

## 2. What strategies could you put in place to minimize these impacts in an organization?

- Having at least two DCs per domain
    - So if one of them goes down, the other can still manage users and computers. It's also possible to change the roles between them if one dies.

- Put a Global Catalog (GC) on all DCs
    - It helps the Infrastructure Master role the most and makes sure searches in the forest still work even if a DC is down.

- Doing backups
    - So you can restore a DC if needed.

- Test FSMO role transfers
    - So you know what to do if a DC fails.

- Monitor your DCs
    - Pretty self-explanatory, just making sure that everything looks fine.

- Having network redundancy
    - If a link goes down, DCs can still communicate and users can still log in.

# Deliverables

- Pour RID Master, PDC Emulator et Infrastructure Master

    - Ouvrir Active Directory Users and Computers.
    - Clic droit sur le domaine → Operations Masters.
    - Choisir l’onglet correspondant (RID, PDC, Infrastructure).
    - Click Change.

- Pour Schema Master

    - Ouvrir ADSI Edit.
    - Connexion à Default Naming Context.
    - Clic droit → Operations Master.
    - Click Change.

- Pour Domain Naming Master

    - Ouvrir Active Directory Domains and Trusts.
    - Clic droit → Operations Master.
    - Click Change.