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
## Configuring Rocky1:
* rocky1 is supposed to be on the OPT network but I could only get it working on the LAN network
* configure network using nmtui
   * IP = 10.0.5.50/24
   * Default Gateway: 10.0.5.1
   * DNS server: 10.0.5.1
* now ping google and other boxes to make sure it works
* install and set up nginx and edit local firewall
``` 
sudo yum install nginx 
systemctl enable nginx
systemctl start nginx
firewall-cmd --zone=public --add-port=80/tcp --permanent
firewall-cmd --reload
```