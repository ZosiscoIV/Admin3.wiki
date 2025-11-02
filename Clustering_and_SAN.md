|           | hyps0101 | hyps0102 |
|-----------|-----------|-----------|
| MAC address | bc:24:11:8d:9c:a4 | bc:24:11:93:87:df |
| Name Under Linux | ens19 | ens19 |
| Linux Bridge | stuVmNets | stuVmNets |


Following some issues, we had to reset the hypervisors and for the ZFS part, the disks can't be used anymore without doing that manipulation :

```
wipefs -a /dev/vdb
wipefs -a /dev/vdc

sgdisk --zap-all /dev/vdb
sgdisk --zap-all /dev/vdc
```


For this lab, we started by creating a second hypervisor and a second VM on the 1st hypervisor (hyps0101) :



Then we created the 3 Linux Bridges on each of the 2 hypervisors :


<img width="1920" alt="image" src="https://github.com/user-attachments/assets/e1b22a95-adb0-40e1-ba66-13013fcd9d48" />



We then created the cluster on hyps0101 : 

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/ec58a2a9-01b8-4b87-b750-6bfe08017c92" />


The second one joined succesfully :
<img width="1909" alt="image" src="https://github.com/user-attachments/assets/c6d7b607-f56b-4643-8656-51bb98b2ee68" />

The new network diagram now looks like this :

<img width="893" height="538" alt="diagram" src="https://github.com/user-attachments/assets/8d8b43b6-c825-4878-8955-e204a9edc349" />


We created the iSCSI : 

<img width="595" height="232" alt="image" src="https://github.com/user-attachments/assets/1a257fb9-0cab-447b-b804-fd7b1cf363b6" />

Then me created the LVM : 

<img width="595" height="343" alt="Capture d’écran 2025-11-02 1326565555555555555555555" src="https://github.com/user-attachments/assets/f05900f8-f4cd-4b67-929b-3f2306523fc8" />


### Validation

VMs can ping eachother before migration :

<img width="669" height="242" alt="Capture d’écran 2025-11-02 134827" src="https://github.com/user-attachments/assets/990e3bc4-fb09-4d7d-81fc-663a406b67fe" />

We then start the migration : 

<img width="599" height="249" alt="Capture d’écran 2025-11-02 135701" src="https://github.com/user-attachments/assets/6d38bb2d-0cce-4720-9e17-3915051bfcf4" />

We can see that during the migration, the pings were still going through and the VM is on the other hypervisor now :

<img width="1705" alt="Capture d’écran 2025-11-02 135938" src="https://github.com/user-attachments/assets/7b6f6450-224b-4551-b91a-208bd554e877" />

