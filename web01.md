## Networking:  
Edit connections via nmtui - make sure you activate ens192 connection, sometimes this isn't auto-connected  
set hostname "web01-james"  
Manually set ipv4 address to 10.0.5.100/24, gateway and dns servers to 10.0.5.2

firewall rules 
```
firewall-cmd --add-port=80/tcp --permanent
firewall-cmd --add-port=22/tcp --permanent
firewall-cmd --reload

systemctl enable httpd
systemctl start httpd
systemctl status httpd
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
Here's the resource I used: https://www.linode.com/docs/guides/how-to-use-one-time-passwords-for-two-factor-authentication-with-ssh-on-centos/
1. install repository
```
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
```
2. install google authenticator 
```
sudo yum install google-authenticator
```
* run ```google-authenticator``` SAVE YOUR SECRET KEY AND VERIFICATION CODES IN CASE SOMETHING GOES WRONG
* Do you want authentication tokens to be time-based (y/n) ```y```
* Do you want me to update your "/home/sammy/.google_authenticator" file (y/n) ```y```
* Do you want to disallow multiple uses of the same authentication
token? This restricts you to one login about every 30s, but it increases
your chances to notice or even prevent man-in-the-middle attacks (y/n) ```y```
* By default, tokens are good for 30 seconds. In order to compensate for
possible time-skew between the client and the server, we allow an extra
token before and after the current time. If you experience problems with
poor time synchronization, you can increase the window from its default
size of +-1min (window size of 3) to about +-4min (window size of 17 acceptable tokens). 
Do you want to do so? (y/n) ```n```
* If the computer that you are logging into isn't hardened against brute-force
login attempts, you can enable rate-limiting for the authentication module.
By default, this limits attackers to no more than 3 login attempts every 30s.
Do you want to enable rate-limiting (y/n) ```y```

3. Configuring OpenSSH
``` sudo vi /etc/pam.d/sshd``` and add the lines **"auth required pam_google_authenticator.so nullok"** and **"auth required pam_unix.so no_warn try_first_pass"**  
``` sudo vi /etc/ssh/sshd_config``` and uncomment the line **"ChallengeResponseAuthentication yes"** and comment out **"ChallengeResponseAuthentication no"**  
``` sudo systemctl restart sshd.service```


4. Add authenticator from chrome webstore and input your secret key to connect. Use this authenticator when attempting to ssh into web01

## redundant-ing 
change gateway and dns to lan VIP (10.0.5.1)