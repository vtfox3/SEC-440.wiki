Start by editing the netplan file: vi /etc/netplan/00-installer-config.yaml  
The file should look something like this: 
```
ethernets:
  ens:160:
    dhcp4: false
    addresses: [10.0.6.11/24]
    gateway4: 10.0.6.1
    nameservers: 
        addresses: [10.0.6.1]
  version:2
```
make sure to ``` netplan apply ```  
**ha2 ip will be 10.0.6.12**  
* edit the hostname of the machine ``` sudo hostnamectl set-hostname ha[#]-james```  
* then edit the hosts file and change the default ubuntu name to the new hostname ``` vi /etc/hosts ```

---

## Load Balancing:
Reference: https://www.haproxy.com/blog/haproxy-configuration-basics-load-balance-your-servers/
1) ```apt install haproxy -y```
2) ```cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.bak```  
[haproxy config file](https://github.com/vtfox3/SEC-440/blob/4982e08f584f997d81e6fcea5ed42d5ce8d1f581/haproxy%20config%20file)

---

## Keepalived
``` 
apt update
apt install keepalived -y
vi /etc/keepalived.conf
```
```vi /etc/keepalived/keepalived.conf```  
[keeplived config](https://github.com/vtfox3/SEC-440/blob/2bfb1081c47d42cee5a39b4126ccb99209479712/keepalived%20config)  
on ha2 change ip to 10.0.6.10/24