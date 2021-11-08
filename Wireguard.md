### Objectives:
* AWS should be able to access Wireguard via ICMP and SSH
* Access endpoint on OPT via HTTP

## Configuration:
**NOTE: I recommend logging into aws on the xubuntu-lan machine to download the keypair that's created at the end of this setup, meaning it's recommended to complete this entire process from within the web browser of the lan machine**
1) Log into AWS Vocarium Console
2) Select AWS Console
3) Under "Build a solution" choose "Launch a virtual machine with EC2"
   * Choose ``` Ubuntu Server 20.04 LTS (HVM), SSD Volume Type - ami-09e67e426f25ce0d7 (64-bit x86) / ami-00d1ab6b335f217cf (64-bit Arm) ```
   * t2 micro
   * default instance details
   * create a SEC440 F21 keypair and upload it to xubuntu-lan: Name the keypair ``` aws-sec440-f21 ```
   * launch the instance   
  
To connect click on the instance name -> connect -> this gives you exact instructions on how to ssh in
4) To SSH into the AWS machine:  
``` chmod 400 Desktop/aws-sec440-f21.pem ```  
``` ssh -i Desktop/aws-sec440-f21.pem ubuntu@ec2-3-88-197-168.compute-1.amazonaws.com ```

## Wireguard and VPN installation:
1) On both aws and xubuntu do the following to install wireguard:
```
sudo apt-get update
sudo apt-get install wireguard
```
2) On both aws and xubuntu do the following to create a keypair:
```
sudo -i
cd /etc/wireguard
umask 077; wg genkey | tee privatekey | wg pubkey > publickey
```
## Configuration on AWS:
```
ip link add wg0 type wireguard
ip addr add 10.0.101.1/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```
## Configuration on Xubuntu:
```
ip link add wg0 type wireguard
ip addr add 10.0.101.2/24 dev wg0
wg set wg0 private-key privatekey
wg set wg0 listen-port 51900
ip link set wg0 up
```
1) To configure xubuntu-lan to be a peer on AWS, copy the public key from xubuntu and paste it into the following command:
```
wg set wg0 peer (xubunut public key goes here) allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900
```
2) To configure AWS to be a peer on xubuntu-lan, copy the public key from AWS and paste it into the following command:
```
wg set wg0 peer (aws public key goes here) allowed-ips 10.0.101.1/32 endpoint (name of aws computer goes here):51900
``` 
## Inbound rules on AWS:
To edit these, click on the name of the instance -> select security tab -> security groups -> edit inbound rules:
1) add "custom udp" rule with the port 51900
## Save configs on both xubuntu and aws:
``` wg showconf wg0 | tee /etc/wireguard/wg0.conf ```
2) addresses are not saved using showconfig so you need to edit the wg0.conf file to add them:
On aws:   
```
[Interface]
ListenPort = 51900
PrivateKey = (private key here)
Address = 10.0.101.1
[Peer]
PublicKey = (paste the public key of xubuntu-lan here)
AllowedIPs = 10.0.101.2/32
Endpoint = 10.0.5.6:51900
```
On xubuntu-lan
```
[Interface]
ListenPort = 51900
PrivateKey = (private key here)
Address = 10.0.101.2
[Peer]
PublicKey = (paste the public key of aws here)
AllowedIPs = 10.0.101.1/32
Endpoint = (aws public ipv4 dns address):51900
PersistentKeepAlive = 25
```
### you should be able to ssh from aws to xubuntu-lan ``` ssh champuser@10.0.101.2 ```

## xubuntu-lan to aws over arbitrary port:
* _shows that connections traverse udp tunnel_  
* On AWS:  
```
mkdir test
cd test
echo "test for port 8888" > index.html
python3 -m http.server 8888
```
* on xubuntu-lan
```
curl httpL//10.0.101.1:8888
```
## forwarding aws to rocky via xubuntu-lan
* on aws edit the ```wg0.conf``` file in ```/etc/wireguard/``` to include the network address of rocky
```
AllowedIps = 10.0.6.0/24  (or in my case rocky is on lan so 10.0.5.0/24)
``` 
### Your final wg0.conf file on xubuntu-lan should look like the following:
```
[Interface]
ListenPort = 51900
PrivateKey = HIDDEN
Address = 10.0.101.2
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j
ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j
ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE
[Peer]
PublicKey = tBsGnPUqj7LaB9xZBrJ4905I6Rj0qioINpUagBW0418=
AllowedIPs = 10.0.101.1/32
Endpoint = ec2-3-88-197-168.compute-1.amazonaws.com:51900
PersistentKeepAlive = 25
```
### Your final wg0.conf file on aws should look like the following:
```
[Interface]
ListenPort = 51900
PrivateKey = HIDDEN
Address = 10.0.101.1
PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j
ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j
ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
[Peer]
PublicKey = CHOgWp7S4aBVvdk/8pYac9nfTYqvjWTVJLnupOHaulM=
AllowedIPs = 10.0.101.2/32, 10.0.6.0/24
Endpoint = 10.0.5.6:51900
```

---

[[WG Reflection]]