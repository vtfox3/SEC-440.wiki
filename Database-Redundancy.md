[This page](https://shift8web.ca/2020/09/how-to-scale-your-wordpress-site-for-enterprise-level-redundancy/) has some good information about scaling WordPress  

---

## HAproxy configuration on both ha1 and ha2
* edit /etc/haproxy/haproxy.cfg 
```
frontend mysql
    bind *:3306
    default_backend mysql_back
backend mysql_back
    balance roundrobin
    server u1 10.0.5.103:3306 check
    server u2 10.0.5.104:3306 check
    server u3 10.0.5.105:3306 check
```

---

## VYOS port forwarding

make sure to do this on both vyos machines

```
set nat destination rule 30 description "port forwarding mysql to replications"
set nat destination rule 30 destination port 33061
set nat destination rule 30 inbound-interface eth1
set nat destination rule 30 protocol tcp
set nat destination rule 30 translation address 10.0.6.10
set nat destination rule 30 translation port 33061

commit
save
```