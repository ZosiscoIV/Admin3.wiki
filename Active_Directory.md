Before starting the lab, we'll need to make some space for the ISOs, for that, we had to run the following commands on both hypervisors, as well as deleting the ZFS disks partition : 

```
wipefs -a /dev/vdb
wipefs -a /dev/vdc

sgdisk --zap-all /dev/vdb
sgdisk --zap-all /dev/vdc
```






