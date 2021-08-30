## Configuring vyos1
* Default user/pwd for vyos1 won't change over the course of this project - **true for all machines**
* Configure the eth0 interface to correspond with the address of vyos1 on the "SEC440 Network Assignments" google-sheet

# **Networking**
Network Adapter 1: SEC440-WAN
Network Adapter 2: SEC440-LAN
Network Adapter 3: SEC440-OPT

1. Configure hostname
```
configure
set system host-name vyos1-yourname
commit
save
exit
```

2. Configure eth0 10.0.17.19/24
```
configure
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address 10.0.17.19/24
commit
save
```
3. Configure eth1 10.0.5.2/24
```

```
4. Configure eth2 10.0.6.2/24
```

```

---
## Configuring xubuntu-wan
* Edit network Connections -> Wired Connection 1 -> IPv4 Settings -- and add a new static address (manual) using the sec440 network assignments sheet
* 