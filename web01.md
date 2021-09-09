## Networking:  
Edit connections via nmtui - make sure you activate ens192 connection, sometimes this isn't auto-connected  
set hostname "web01-james"  
Manually set ipv4 address to 10.0.5.100/24, gateway and dns servers to 10.0.5.2

firewall rules 
```
firewall-cmd --add-port=80/tcp --permanent
firewall-cmd --add-port=22/tcp --permanent
```

Make sure to secure ssh
```
sudo vi /etc/ssh/sshd_config
-> Then change "#PermitRootLogin yes" to "PermitRootLogin no"
sudo systemctl reload sshd
```
set up httpd
```
yum install httpd
```

## Configuring MFA:
1. install repository
```
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
```
2. install google authenticator 
```
sudo yum install google-authenticator
```
use authenticator app on chrome web store

## redundant-ing 
change gateway and dns to lan VIP (10.0.5.1)