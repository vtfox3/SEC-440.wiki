* Default user/pwd for vyos is located in "default vm password" document - this is changed and new passwords on my phone
```
configure
set system login user <name> authentication plaintext-password <password>
commit
save
```
* Configure the interfaces 
* only allow ssh on lan
* create nat source rules

# **Networking**  
Network Adapter 1: SEC440-WAN  
Network Adapter 2: SEC440-LAN  
Network Adapter 3: SEC440-OPT  

1. Configure hostname
```
configure
set system host-name vyos1-james
set system name-server 10.0.17.2
```

2. Configure eth0 10.0.17.19/24
3. Configure eth1 10.0.5.2/24
4. Configure eth2 10.0.6.2/24
```
configure
delete interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address 10.0.17.19/24
set interfaces ethernet eth1 address 10.0.5.2/24
set interfaces ethernet eth1 description SEC440-LAN
set interfaces ethernet eth2 address 10.0.6.2/24
set interfaces ethernet eth2 description OPT-VRRP
commit
save
```
5. Setting nat rules
```
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade

set nat destination rule 10 description "Port Forwarding HTTP from WAN to Web01"
set nat destination rule 10 destination port 80
set nat destination rule 10  inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.5.100

set nat source rule 20 description "Port Forwarding SSH from WAN to Web01"
set nat source rule 20 destination port 22
set nat source rule 20 inbound-interface eth0
set nat source rule 20 protocol tcp
set nat source rule 20 translation address 10.0.5.100
```
6. set static route, dns forwarding, ssh listen address
```
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding listen-address 10.0.5.2
set service dns forwarding system
set service ssh listen-address 10.0.5.2
``` 

## High availability setup

to view vrrp status ``` run show vrrp ```  
  
wan
```
set high-availability vrrp group wangroup9 vrid 159
set high-availability vrrp group wangroup9 interface eth0
set high-availability vrrp group wangroup9 virtual-address 10.0.17.109/24
```
lan
```
set high-availability vrrp group langroup9 vrid 10
set high-availability vrrp group langroup9 interface eth1
set high-availability vrrp group langroup9 virtual-address 10.0.5.1/24
```
opt
```
set high-availability vrrp group optgroup9 vrid 20
set high-availability vrrp group optgroup9 interface eth2
set high-availability vrrp group optgroup9 virtual-address 10.0.6.1/24
```
setting priority - vyos1 will have higher priority than vyos2
```
set high-availability vrrp group langroup9 priority 200
set high-availability vrrp group wangroup9 priority 200
set high-availability vrrp group optgroup9 priority 200
```
preemption - if master router fails, preemption delay is the time between the failure and when the master status is transferred to the backup router
```
set high-availability vrrp group wangroup9 preempt-delay 10
set high-availability vrrp group langroup9 preempt-delay 10
set high-availability vrrp group optgroup9 preempt-delay 10
```
set dns forwarder for web01 (do the same on vyos2)
```
set service dns forwarding listen-address 10.0.5.2
set service dns forwarding allow-from 10.0.5.0/24
commit
save 
```

setting up redundant forwarding
```
set service dns forwarding allow-from 10.0.17.0/24
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding listen-address 10.0.17.109
commit
save
```