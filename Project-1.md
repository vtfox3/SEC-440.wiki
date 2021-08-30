## Configuring vyos1
* Default user/pwd for vyos1 won't change over the course of this project - **true for all machines**
* Configure the eth0 interface to correspond with the address of vyos1 on the "SEC440 Network Assignments" google-sheet

1. Configure hostname
```
configure
set system host-name vyos1-yourname
commit
save
exit
```

2. Configure eth0
```
configure
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address [address]/[netmask]
commit
save
```
---
## Configuring xubuntu-wan
