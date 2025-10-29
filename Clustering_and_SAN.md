|           | hyps0101 | hyps0102 |
|-----------|-----------|-----------|
| MAC address | bc:24:11:8d:9c:a4 | bc:24:11:93:87:df |
| Name Under Linux | ens19 | ens19 |
| Linux Bridge | stuVmNets | stuVmNets |


Following some issues, we had to reset the hypervisors and for the ZFS part, the disks can't be used anymore without doing that manipulation :

```
sudo wipefs -a /dev/sdb
sudo wipefs -a /dev/sdc

sudo sgdisk --zap-all /dev/sdb
sudo sgdisk --zap-all /dev/sdc
```


For this lab, we started by creating a second hypervisor and a second VM on the 1st hypervisor (hyps0101) :



Then we created the 3 Linux Bridges on each of the 2 hypervisors :


<img width="1092" height="99" alt="image" src="https://github.com/user-attachments/assets/81eb8de1-b18d-4278-a0de-16bbb3e9db6c" />

We then created the cluster on hyps0101 : 

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/ec58a2a9-01b8-4b87-b750-6bfe08017c92" />





