[This page](https://medium.com/@euroart93/wordpress-db-replication-sync-e4729f0730e3) is a guide to database replication and sync  
### **[This one](https://www.vultr.com/docs/configure-mysql-group-replication-on-ubuntu-20-04) is the one I used**

## Installing MySQL server:
* install mysql-server:  
``` $ sudo apt install mysql-server ```  
* set a root password  
``` $ sudo mysql_secure_installation ```  
## Generate the Group Replication Name:  
* on server 1 log into mysql as root  
``` $ sudo mysql -u root -p ```  
enter your mysql server root password  
* generate the uuid  
``` mysql> SELECT UUID(); ```  
**make note of the uuid, it will be used when configuring each server**  
now exit mysql: ``` mysql> quit; ```

---

## [[Configure Server 1:]]

---

## [[Configure Server 2:]]

---

## [[Configure Server 3:]]

---
I got all of this to work but I broke it somehow, here's [evidence](https://github.com/vtfox3/SEC-440/issues/1#issue-1034293074) that it worked at one point