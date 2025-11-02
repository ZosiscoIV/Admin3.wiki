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

<img width="140" height="71" alt="image" src="https://github.com/user-attachments/assets/4ab78327-fc22-4215-94ea-8cd0bcd404b9" />




