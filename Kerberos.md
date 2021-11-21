## [[FS01]]:  
All of the configurations for this machine are done in the command line:
* Turn updates to manual --> select otion #5
```
sconfig 
``` 



* Set timezone --> will show the current setting 
``` 
tzutil /g 
``` 



* Set IP 
``` 
netsh interface ipv4 show config 
``` 

``` 
netsh interface ipv4 set address name="YOUR INTERFACE NAME" static IP_ADDRESS SUBNET_MASK GATEWAY 
```

* Disable dhcp --> take note of the first #
``` 
netsh interface ipv4 show inter 
``` 

``` 
netsh interface ipv4 set interface [first number] dadtransmits=0 store=persistent 
```
* Set DNS 
``` 
netsh
``` 

``` 
interface show ip config 
``` 

```
interface ip set dns "Ethernet0" static [DNS address] 
```

* Joining the domain: 
``` 
netdom.exe join %computername% /domain:DomainName /UserD:DomainName\UserName /PasswordD:Password 
```