## Configuring vyos1
* Default user/pwd for vyos1 won't change over the course of this project
* Configure the eth0 interface to correspond with the address of vyos1 on the "SEC440 Network Assignments" google-sheet
```
configure
set system host-name vyos1-yourname
commit
save
exit
```
