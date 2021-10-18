[[Availability And Redundancy Reflection]]
# Application Redundancy 

## Configuring the machines
u1, u2, and u3 should be on the LAN network, next to the webserver, as they are also handling data. 
* edit the hostname using ``` sudo hostnamectl set-hostname u[#]-james ```
### Netplan config for u1-3 is as follows, using addresses 103, 104, and 105:
```
ethernets:
  ens:160:
    dhcp4: false
    addresses: [10.0.5.103/24]
    gateway4: 10.0.5.1
    nameservers: 
        addresses: [10.0.5.1]
  version:2
```
* ``` sudo netplan apply ```
* change default ubuntu name in ``` /etc/hosts ``` to hostname

[[Configuring Wordpress]]
## Installing dependencies for wordpress
[This guide](https://ubuntu.com/tutorials/install-and-configure-wordpress#1-overview) was helpful in the installation process: do so on all 3 machines
* installing PHP and Apache
```
sudo apt update
sudo apt install apache2 \
                 ghostscript \
                 libapache2-mod-php \
                 mysql-server \
                 php \
                 php-bcmath \
                 php-curl \
                 php-imagick \
                 php-intl \
                 php-json \
                 php-mbstring \
                 php-mysql \
                 php-xml \
                 php-zip
```
* Installing wordpress
```
sudo mkdir -p /srv/www
sudo chown www-data: /srv/www
curl https://wordpress.org/latest.tar.gz | sudo -u www-data tar zx -C /srv/www
```
## Configuring Apache for Wordpress
``` sudo vi /etc/apache2/sites-available/wordpress.conf ```
and input the following:
```
<VirtualHost *:80>
    DocumentRoot /srv/www/wordpress
    <Directory /srv/www/wordpress>
        Options FollowSymLinks
        AllowOverride Limit Options FileInfo
        DirectoryIndex index.php
        Require all granted
    </Directory>
    <Directory /srv/www/wordpress/wp-content>
        Options FollowSymLinks
        Require all granted
    </Directory>
</VirtualHost>
```
* enable the apache site: ``` sudo a2ensite wordpress ```
* enable url rewriting: ``` sudo a2enmod rewrite ```
* disable default site ``` sudo a2dissite 000-default ```
* reload apache2 ``` sudo service apache2 reload ```

## Creating MySQL database
* This is necessary to configure wordpress
```
sudo mysql -u root

mysql> CREATE DATABASE wordpress;

mysql> CREATE USER wordpress@localhost IDENTIFIED BY '<password>';

mysql> GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP,ALTER
 -> ON wordpress.*
 -> TO wordpress@localhost

mysql> FLUSH PRIVLIGES;

mysql> quit
```
``` sudo service mysql start ```

## Configure Wordpress to use database:
``` sudo -u www-data cp /srv/www/wordpress/wp-config-sample.php /srv/www/wordpress/wp-config.php ```  

and set database creds in config file:

```
sudo -u www-data sed -i 's/database_name_here/wordpress/' /srv/www/wordpress/wp-config.php
sudo -u www-data sed -i 's/username_here/wordpress/' /srv/www/wordpress/wp-config.php
sudo -u www-data sed -i 's/password_here/<your-password>/' /srv/www/wordpress/wp-config.php
```