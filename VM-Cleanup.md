## Clearing up old boxes:  
Start by shutting down and renaming the following boxes with the "old-" prefix:
* ha1
* ha2
* u1
* u2
* u3
* vyos2
* web01 
* web02
## Restore vyos1 to it's pre-redundant state:
* change eth1 IP to 10.0.5.1 and eth2 IP to 10.0.6.1
* check that the DNS forwarding is listening to both of the above addresses so OPT and LAN can forward DNS.   
Check this with: 
``` 
show service dns forwarding listen-address 
```  
* completely remove high-availability:
```
delete high-availability 
```