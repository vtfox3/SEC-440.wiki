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
4) Once you're in the aws machine: ``` chmod 400 Desktop/aws-sec440-f21.pem ```  
``` ssh -i Desktop/aws-sec440-f21.pem ubuntu@ec2-3-88-197-168.compute-1.amazonaws.com ```