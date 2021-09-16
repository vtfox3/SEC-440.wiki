Add "optgroup9" to high availability setup. This config is located in the high-availability section [here](https://github.com/vtfox3/SEC-440/wiki/vyos1) and [here ](https://github.com/vtfox3/SEC-440/wiki/vyos2)

## Rules for haproxy 1 and 2
```
set nat destination rule 30 destination port 80
set nat destination rule 30 protocol tcp
set nat destination rule 30 inbound-interface eth2
```