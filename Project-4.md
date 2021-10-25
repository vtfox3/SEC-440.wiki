[[Availability And Redundancy Reflection]]
# Application Redundancy 

## Configuring the machines
u1, u2, and u3 should be on the LAN network, next to the webserver, as they are also handling data. 
* edit the hostname using ``` sudo hostnamectl set-hostname u[#]-james ```
### Netplan config for u1-3 is as follows, using addresses 103, 104, and 105:
```
ethernets:
  ens:160:
    dhcp4: false
    addresses: [10.0.5.103/24]
    gateway4: 10.0.5.1
    nameservers: 
        addresses: [10.0.5.1]
  version:2
```
* ``` sudo netplan apply ```
* change default ubuntu name in ``` /etc/hosts ``` to hostname

---
# Steps:

## 1. [[Configuring Wordpress]]
## 2. [[Database Replication]]
## 3. [[Database Redundancy]]

---


## [[Reflection]]