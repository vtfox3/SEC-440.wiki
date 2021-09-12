* Edit network Connections -> Wired Connection 1 -> IPv4 Settings -- and add a new static address (manual) using the sec440 network assignments sheet
* DNS just use 8.8.8.8
* Default gateway for WAN is 10.0.17.19
## redundant-ing
change gateway and dns to wan VIP (10.0.17.109)
  
  
  
In order to be able to ARP, when attempting to ```sudo apt-get update -y``` and ```sudo apt install net-tools``` I keep getting errors saying it cannot connect. for some reason this works perfectly fine on xubuntu-lan