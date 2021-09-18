Add "optgroup9" to high availability setup. This config is located in the high-availability section [here](https://github.com/vtfox3/SEC-440/wiki/vyos1) and [here ](https://github.com/vtfox3/SEC-440/wiki/vyos2)

## Rules for haproxy 1 and 2
```
set nat source rule 20 description "OPT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade
```
