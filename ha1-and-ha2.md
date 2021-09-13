Start by editing the netplan file: vi /etc/netplan/00-installer-config.yaml  
The file should look something like this: 
```
ethernets:
  ens:160:
    dhcp4: false
    addresses: [10.0.6.11/24]
    gateway4: 10.0.6.2
    nameservers: 
        addresses: [10.0.6.2]
  version:2
```
make sure to ``` netplan apply ```  
**ha2 ip will be 10.0.6.12**