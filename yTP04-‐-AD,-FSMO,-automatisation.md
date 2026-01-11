# Partie 1 : FSMO
## Objectif
Nous allons approfondir les notions de rôles FSMO (Flexible Single Master Operation) qui sont des rôles spéciaux attribués à des contrôleurs de domaine (DC) spécifiques pour gérer certaines opérations critiques de l'annuaire Active Directory. Il existe 5 rôle que nous avons décris dans le TP précédent. Pour mieux comprendre tout ça nous allons effectuer des manips pour chaque rôles :

- Schema Master
- Domain Naming Master
- RID Master
- PDC Emulator
- Infrastructure Master

Pour réaliser nos tests, nous allons légèrement modifier notre infrastructure. Au départ, nous ne disposions que d’un seul contrôleur de domaine (DC) qui détenait l’ensemble des rôles. Dans le cadre de ce TP, nous allons promouvoir notre machine cliente en tant que second DC. Ensuite, pour chaque rôle que nous souhaitons tester, nous transférerons ce rôle vers le nouveau DC. Ainsi, le premier DC conservera tous les rôles, à l’exception de celui en cours de test, qui sera temporairement attribué au second DC. Pour commencer on va configurer le client pour qu'il soit notre 2eme DC :

- Changer son nom pour DC2

<details>
<summary>Images</summary>

<img width="915" height="691" alt="image" src="https://github.com/user-attachments/assets/59134d21-73df-4dd4-b6af-161ec9b2d3c0" />

Puis redémarrer le serveur.

</details>

- Configurer l'heure

<details>
<summary>Images</summary>

<img width="912" height="690" alt="image" src="https://github.com/user-attachments/assets/743e2482-f833-4f97-86be-0a00bba5ca1e" />

</details>


- Lui mettre une IP statique (au lieu de DHCP)

<details>
<summary>Images</summary>

<img width="916" height="688" alt="image" src="https://github.com/user-attachments/assets/2261bc0b-0e9c-45f5-8c84-b0a16b013f8d" />
<img width="909" height="685" alt="image" src="https://github.com/user-attachments/assets/3defaf05-6681-43b7-abb6-c5c1c1134827" />

</details>


- Lui ajouter le rôle d'AD

<details>
<summary>Images</summary>

<img width="915" height="689" alt="image" src="https://github.com/user-attachments/assets/5ff8ac7d-73e8-42db-b60b-d68a9f7f4894" />

</details>


- Le promouvoir en DC

<details>
<summary>Etapes</summary>

- Cliquer sur promote 

<img width="913" height="692" alt="image" src="https://github.com/user-attachments/assets/520eac66-7621-4cac-992e-7804eac2d75e" />

- On choisi "Add a DC to a existing domain" car nous avons déjà créé notre forêt avec comme domaine stu42.lab et nous voulons avoir 2 DC dans ce même domaine.

<img width="915" height="694" alt="image" src="https://github.com/user-attachments/assets/1204f204-6c36-4cdf-aec2-cef00e28eb05" />

- On a un message d'erreur 

<img width="679" height="504" alt="image" src="https://github.com/user-attachments/assets/93028cb8-1a36-45af-aaad-1f76c241f03e" />

- Il faut donc choisi explicitement le compte admin.

<img width="915" height="685" alt="image" src="https://github.com/user-attachments/assets/c83aa065-2505-4970-86c2-50f05cc26be6" />

- Le reste on laisse tout par défaut et on peut installer.

Note : si problème, consulter la doc du TP03.

<img width="914" height="687" alt="image" src="https://github.com/user-attachments/assets/f6edfdca-03ce-435b-a477-24e4613d90f6" />

</details>

- Maintenant on peut voir grâce à ``netdom query fsmo` que le DC1 détiens les 5 rôles.

<details>
<summary>Images</summary>

<img width="912" height="688" alt="image" src="https://github.com/user-attachments/assets/edc098e8-cd7b-4992-8e27-822555e347c2" />

</details>

Et voilà nous somme maintenant prêt pour tester les 5 rôles.


## Schema Master
### Transférer le rôle de Schema master du DC1 au DC2
- On se rends sur DC2
- Puis il faut installer le "snap-in" pour avoir accès à la bonne console grâce à la commande `regsvr32 schmmgmt.dll`.

<details>
<summary>Images</summary>

<img width="912" height="689" alt="image" src="https://github.com/user-attachments/assets/4a212f27-de5c-4411-b1dd-2527440bdda2" />

</details>


- Puis on fait `win + r` et on tape mmc.exe

<details>
<summary>Images</summary>

<img width="913" height="690" alt="image" src="https://github.com/user-attachments/assets/079f4c9d-e8b7-40b0-bef5-9356171eff8d" />

</details>

- Dans la console, on change le DC actif pour DC2

<details>
<summary>Images</summary>

<img width="675" height="465" alt="image" src="https://github.com/user-attachments/assets/f77fa06b-cb2b-41af-9ae3-7da42b70bfe0" />
<img width="669" height="464" alt="image" src="https://github.com/user-attachments/assets/aa5541e1-181d-42f0-a33e-b59c930ccc2b" />

</details>

- Puis on ajoute le snap-in de la console du fsmo schema

<details>
<summary>Images</summary>

<img width="911" height="691" alt="image" src="https://github.com/user-attachments/assets/6ce3589f-dc17-46be-b63c-979016fb3118" />
<img width="601" height="425" alt="image" src="https://github.com/user-attachments/assets/ba1c31c1-1e71-4ef3-8543-f9873d168c5f" />

</details>

- Maintenant que nous avons accès à la console on fait click droit dessus pour changer de DC le Schema Master vers le DC2.

<details>
<summary>Images</summary>

<img width="677" height="464" alt="image" src="https://github.com/user-attachments/assets/0898b1ce-09f0-439f-bcc1-cfa029bfad0c" />
<img width="677" height="465" alt="image" src="https://github.com/user-attachments/assets/03e594ab-af4a-44e2-892f-7ebcc9f886b1" />
<img width="914" height="687" alt="image" src="https://github.com/user-attachments/assets/ea4bd8b4-97c1-43a1-86f7-2f8bcc3e75b2" />

</details>

### Tests
Maintenant que DC1 ne gère plus le rôle Schema Master on peut faire nos test.

- Éteindre le contrôleur de domaine détenant le rôle de Schema Master (DC2).

<details>
<summary>Images</summary>

<img width="1919" height="809" alt="image" src="https://github.com/user-attachments/assets/0167cc3b-ed17-49f0-b56c-4f66f2ad1a38" />

</details>

- Tenter d'ajouter un nouvel attribut au schéma Active Directory en utilisant ADSI Edit sur DC1.

<details>
<summary>Images</summary>

<img width="913" height="688" alt="image" src="https://github.com/user-attachments/assets/60279af6-45a3-4405-8c5c-0abd98188816" />
<img width="772" height="512" alt="image" src="https://github.com/user-attachments/assets/41f31528-0811-4ce7-8db4-b8cc493896dc" />
<img width="769" height="510" alt="image" src="https://github.com/user-attachments/assets/d9157b89-1154-479d-a14d-821cbfe933d7" />

</details>

- Comme on peut le voir sur l'image, on ne peut pas faire de nouveau attribut

<details>
<summary>Images</summary>

<img width="915" height="691" alt="image" src="https://github.com/user-attachments/assets/3aee6f0a-ad81-4bb9-a9be-80a858922ea1" />

</details>

Ou alors :
<details>
<summary>Images</summary>

<img width="916" height="691" alt="image" src="https://github.com/user-attachments/assets/b319b6b9-34ab-486e-8e5c-b17ad0080929" />

</details> 

### Conclusion
Etant donnée qu'on a plus le rôle de Schema Master et que le DC2 qui l'a est éteinds, on ne peux que lire les schéma mais pas créer d'attribut.


## Domain Naming Master
### Changer le rôle vers le DC2

- Dans powershell executer ces commandes : `Import-Module ActiveDirectory`, `Move-ADDirectoryServerOperationMasterRole -Identity "DC1" -OperationMasterRole DomainNamingMaster`, `netdom query fsmo`

<details>
<summary>Images</summary>

<img width="916" height="688" alt="image" src="https://github.com/user-attachments/assets/85edde5b-d3a4-45d0-9644-659476a975bc" />

</details>

### Tester
- On coupe le DC2

<details>
<summary>Images</summary>

<img width="916" height="688" alt="image" src="https://github.com/user-attachments/assets/b0cfa645-8128-4529-9ef4-c3a82d34a159" />

</details>

- Essayez d'ajouter un nouveau domaine à la forêt en utilisant l'outil "Active Directory Domains and Trusts". On ne peut pas ajouter de nouveau domaine.

<details>
<summary>Images</summary>

<img width="776" height="536" alt="image" src="https://github.com/user-attachments/assets/c4245e1a-5de1-4919-ae12-7f66e78abeb1" />

</details>

- C'est le cas car nous ne somme pas Domain Naming Master sur DC1, les doits nécessaires ne peuvent donc pas être validés.


## RID Master
### Changer le rôle vers le DC2
- Dans powershell executer ces commandes : `Import-Module ActiveDirectory`, `Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole RIDMaster`, `netdom query fsmo`

<details>
<summary>Images</summary>
<img width="873" height="548" alt="image" src="https://github.com/user-attachments/assets/953da987-4e24-4a37-a4cf-a1c44bcc28fd" />
</details>

### Tester

<details>
<summary>Images</summary>
<img width="916" height="691" alt="image" src="https://github.com/user-attachments/assets/d2e24450-d45b-4692-98ff-402487413e41" />
<img width="920" height="695" alt="image" src="https://github.com/user-attachments/assets/70174e0f-47eb-4596-9253-7e05ac1471da" />
<img width="910" height="688" alt="image" src="https://github.com/user-attachments/assets/4a34cfa2-bc29-49af-a088-6919d19ae8a9" />
<img width="677" height="480" alt="image" src="https://github.com/user-attachments/assets/53623323-5e2c-4719-bcdd-c8e79dcca758" />
</details>

- On a créer 10+ nouveau utilisateurs sans rencontrer d'erreur cependant comme chaque objet à un SID unique et que ce SID se compose entre autre d'un RID, si notre pool est épuisé nous ne pouvons plus créer de nouvel objet. 



## PDC Emulator
### Changer le rôle vers le DC2
- Dans powershell executer ces commandes : `Import-Module ActiveDirectory`, `Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole PDCEmulator`, `netdom query fsmo`

<details>
<summary>Images</summary>
<img width="918" height="691" alt="image" src="https://github.com/user-attachments/assets/45b9d101-178b-4414-b3ee-ce995baa8fa2" />
</details>


### Tester

- On éteints DC2 puis on essaye de reset le password d'un user

<details>
<summary>Images</summary>
<img width="673" height="473" alt="image" src="https://github.com/user-attachments/assets/80fac926-6377-4539-bea7-6f6be988b92d" />
<img width="675" height="480" alt="image" src="https://github.com/user-attachments/assets/008d52f1-d897-479d-bcf0-7fd7f7685e2a" />
<img width="674" height="480" alt="image" src="https://github.com/user-attachments/assets/18755a29-da5c-4f31-a65e-d38ea8c8ecc2" />
</details>

- Puis on essaye de s'y connecter avec le nouveau password

<details>
<summary>Images</summary>
<img width="919" height="692" alt="image" src="https://github.com/user-attachments/assets/17a7e8a8-12ad-4f23-a713-9f53da813c6a" />
<img width="910" height="690" alt="image" src="https://github.com/user-attachments/assets/745e04b1-9f7b-41b4-b881-21f706f13b54" />
</details>

- ça ne fonctionne pas, on essaie avec l'ancien password

<details>
<summary>Images</summary>
<img width="916" height="688" alt="image" src="https://github.com/user-attachments/assets/0e847f23-1d36-421e-af47-933eab17fc8e" />
</details>

- Ca fonctionne. Pour conclure, tant que le DC qui a le rôle PDCEmulator n'est pas actif la cohérence immédiate des MDP dans le domaine est compromise. On ne peut donc pas correctement redéfinir un password sur les users.




## Infrastructure Master
### Changer le rôle vers le DC2
- Dans powershell executer ces commandes : `Import-Module ActiveDirectory`, `Move-ADDirectoryServerOperationMasterRole -Identity "DC2" -OperationMasterRole InfrastructureMaster`, `netdom query fsmo`

<details>
<summary>Images</summary>
<img width="863" height="225" alt="image" src="https://github.com/user-attachments/assets/32c6309e-d23a-4e05-9670-0d1bef2c2232" />
</details>

### Tests
- Pour faire les test il nous faudrait créer on nouveau domaine et donc une nouvelle machine Windows mais nous ne le feront pas car un peu trop complexe pour ce que c'est. Mais si nous le faisions voici ce qu'il se passerait : le déplacement de l'objet est bien effectué mais dans les références croisées le groupe peut encore afficher l'ancienne référence (ancien SID, ancien DN).

- Donc sans l'infrastructure master les références inter-domaines ne sont pas mise à jour correctement.











<details>
<summary>Images</summary>


</details>

# Partie 2 
## Objectif
Dans ce TP nous allons configurer un moyen pour les RH de rajouter/supprimer des users de l'active directory sans qu'il n'y ait complètement accès. Pour cela nous devrons d'abord configurer un dossier file sharing modifiable uniquement pour un membre du groupe RH puis et dans ce dossier se trouvera un fichier Excel (.csv) où RH pourra indiquer les users à créer ou à supprimer. Ensuite coté serveur, un scheduler s'occupera de lancer toutes les heures un script qui lit les données du fichier .csv et de créer/supprimer réellement les users dans l'AD.

## Nouveau groupe
- Tout d'abord on créer le nouveau groupe

<details>
<summary>Images</summary>

<img width="916" height="686" alt="image" src="https://github.com/user-attachments/assets/050f5dfc-5ef7-4e8d-9549-854bbe98b2c8" />

</details>

- Puis on y assigne un user (pour l'exemple on a assigné Timothy)

## File sharing
On va mettre en place un dossier partagé entre tout les users, seul HR pourra le modifier.

- On créer un dossier sur le disque sur serveur DC1 et on y mets nos fichiers Excel (qui seront remplis par le RH)

<details>
<summary>Images</summary>
<img width="915" height="685" alt="image" src="https://github.com/user-attachments/assets/5620acb9-170a-4e71-a08f-11b7819cb0db" />
<img width="695" height="514" alt="image" src="https://github.com/user-attachments/assets/77c520ae-e61a-4158-96cd-e11d891c12a3" />
</details>

- Ensuite on donne les permissions write pour HR et on retire les autres membres

<details>
<summary>Images</summary>
<img width="698" height="548" alt="image" src="https://github.com/user-attachments/assets/531fc90f-f159-4ddc-b490-9533d32c7175" />
<img width="734" height="548" alt="image" src="https://github.com/user-attachments/assets/73f97f90-4819-4fdd-b5fc-5e73b9d9484c" />
</details>

- On fait une nouvelle GPO

<details>
<summary>Images</summary>
<img width="910" height="692" alt="image" src="https://github.com/user-attachments/assets/d77326ee-454b-420e-9165-195734caacf3" />
</details>

- Et on y mets un mapped drive 

<details>
<summary>Images</summary>
<img width="705" height="508" alt="image" src="https://github.com/user-attachments/assets/7477854f-952e-49a3-a137-69118f91adbc" />
<img width="700" height="511" alt="image" src="https://github.com/user-attachments/assets/0fa6ea5d-4505-4179-bbe2-0e4638d717c6" />
<img width="707" height="515" alt="image" src="https://github.com/user-attachments/assets/9bfa69c8-154b-4c4a-bb6f-c65c7404da12" />
</details>


- On peut alors tester : on se connecte à l'utilisateur Timothy (groupe HR) depuis n'importe quelle machine qui est dans le domaine, on accède au dossier partagé et on tente d'y créer un fichier

<details>
<summary>Images</summary>
<img width="918" height="690" alt="image" src="https://github.com/user-attachments/assets/f0baa1c1-95da-469a-8af9-a8dfe3b59645" />
<img width="922" height="694" alt="image" src="https://github.com/user-attachments/assets/9383f1e7-b637-4e7b-9a04-5613b073c56f" />
</details>

- Ca fonctionne, on fait la même chose mais sur l'utilisatreur maxime (groupe etudiants)

<details>
<summary>Images</summary>
<img width="912" height="686" alt="image" src="https://github.com/user-attachments/assets/8860868d-e829-4808-a98c-b7909abbfb2d" />
<img width="919" height="692" alt="image" src="https://github.com/user-attachments/assets/39e20258-1e35-49a6-b265-7d86d65c98c7" />
</details>

- Ca ne fonctionne pas, on a donc bien on dossier modifiable que par le groupe RH.

Maintenant on va faire les scripts qui vont créer/supprimer les users

- fais un dossier Scripts et on y mets ces 2 scripts : `CreateUsers.ps1`
```
# Chemin du fichier CSV
$csvPath = "\\10.42.1.1\HRShare\creation.csv"

# Importer le CSV
$users = Import-Csv $csvPath

foreach ($user in $users) {
    $username = $user.Username
    $password = $user.Password

    # Vérifier si l'utilisateur existe déjà
    if (-not (Get-ADUser -Filter {SamAccountName -eq $username})) {
        # Créer le nouvel utilisateur
        New-ADUser `
            -SamAccountName $username `
            -Name $user.Name `
            -GivenName $user.FirstName `
            -Surname $user.LastName `
            -AccountPassword (ConvertTo-SecureString $password -AsPlainText -Force) `
            -Enabled $true

        Write-Host "Utilisateur $username créé avec succès."
    } else {
        Write-Host "Utilisateur $username existe déjà."
    }
}
```

- et `DeleteUsers.ps1`

```
# Chemin du fichier CSV
$csvPath = "\\10.42.1.1\HRShare\suppression.csv"

# Importer le CSV
$users = Import-Csv $csvPath

foreach ($user in $users) {
    $username = $user.Username

    # Vérifier si l'utilisateur existe
    $adUser = Get-ADUser -Filter {SamAccountName -eq $username}
    if ($adUser) {
        # Supprimer l'utilisateur
        Remove-ADUser -Identity $adUser -Confirm:$false
        Write-Host "Utilisateur $username supprimé avec succès."
    } else {
        Write-Host "Utilisateur $username non trouvé."
    }
}
```

<details>
<summary>Images</summary>
<img width="921" height="696" alt="image" src="https://github.com/user-attachments/assets/24f0b4de-8985-4e25-9e35-9df3c4cdcc63" />
edit
<img width="918" height="693" alt="image" src="https://github.com/user-attachments/assets/ab07526f-d84c-4f21-9513-a22395156c44" />
</details>

- Puis sur l'utilisateur HR on peut ajouter des données dans le fichier Excel 

<details>
<summary>Images</summary>
<img width="776" height="602" alt="image" src="https://github.com/user-attachments/assets/7850a110-2afd-4233-b2db-5b43320d66ce" />
<img width="918" height="689" alt="image" src="https://github.com/user-attachments/assets/d43b0397-51f3-4c16-9b02-559be0f6c22b" />
</details>

- Ensuite coté serveur on peut tester en exécutant les scripts puis voir si les users sont bien créés dans l'AD puis supprimés

<details>
<summary>Images</summary>

- Ajouter

<img width="254" height="56" alt="Screenshot_136" src="https://github.com/user-attachments/assets/3dc50fbe-1e16-4a1a-b2e6-b7489e873de7" />
<img width="864" height="610" alt="Screenshot_137" src="https://github.com/user-attachments/assets/f5694624-d634-40fc-aeb1-7ad039797d86" />

- Supprimer

<img width="293" height="59" alt="Screenshot_138" src="https://github.com/user-attachments/assets/405189fb-4acb-40c4-8a9e-409d387d63eb" />
<img width="869" height="646" alt="Screenshot_139" src="https://github.com/user-attachments/assets/07c2b7fe-038e-4371-8d9f-a6d596158e92" />

</details>

- Ensuite sur le server on va dans "tools" > "task sheduler" et on configure un sheduler qui va executer notre script toutes les heures, on doit en créer 2 : un par script

<details>
<summary>Images</summary>
<img width="868" height="612" alt="Screenshot_140" src="https://github.com/user-attachments/assets/22f24c9f-e83e-4775-be09-d511676757df" />
<img width="868" height="650" alt="Screenshot_141" src="https://github.com/user-attachments/assets/d99ab8e6-6e5c-4b74-b60e-23abc2d418a7" />
<img width="864" height="649" alt="Screenshot_142" src="https://github.com/user-attachments/assets/9b9ccc3f-cd81-4caf-ac70-cd9d75d27da6" />
<img width="867" height="651" alt="Screenshot_143" src="https://github.com/user-attachments/assets/5da229be-bb5d-467a-a5f5-eed096f989be" />
</details>