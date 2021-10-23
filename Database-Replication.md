[This page](https://medium.com/@euroart93/wordpress-db-replication-sync-e4729f0730e3) is a guide to database replication and sync  
**[This one](https://www.vultr.com/docs/configure-mysql-group-replication-on-ubuntu-20-04) is the one I used**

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
edit the config file  
``` sudo vim /etc/mysql/my.cnf ```  
paste this at the end of the file, replace **10.0.5.103** with the address of server 1, **5.104** and **5.105** with server 2 and 3 respectively, and **loose-group_replication_group_name** with the UUID you noted earlier:  
``` 
[mysqld]

server_id=1 
bind-address=0.0.0.0
gtid_mode=ON 
enforce_gtid_consistency=ON
binlog_checksum=NONE

plugin_load_add='group_replication.so'
group_replication_single_primary_mode=OFF
loose-group_replication_group_name="00000000-1111-2222-3333-444444444444"
loose-group_replication_start_on_boot=OFF
loose-group_replication_local_address= "10.0.5.103:33061"
loose-group_replication_group_seeds="10.0.5.103:33061, 10.0.5.104:33061, 10.0.5.105:33061"
loose-group_replication_bootstrap_group=OFF
report_host=10.0.5.103
```
save and close  
* restart mysql server to apply changes  
``` sudo service mysql restart ``` 
## Create a replication user:
login to mysql on server 1  
``` $ sudo mysql -u root -p ```  
* create the replication user: **replace EXAMPLE_PASSWORD** with your own password  
```
mysql> SET SQL_LOG_BIN=0;
mysql> CREATE USER 'replication_user'@'%' IDENTIFIED WITH mysql_native_password BY 'EXAMPLE_PASSWORD';
mysql> GRANT REPLICATION SLAVE ON *.* TO 'replication_user'@'%';
mysql> FLUSH PRIVILEGES;
mysql> SET SQL_LOG_BIN=1;
mysql> CHANGE MASTER TO MASTER_USER='replication_user', MASTER_PASSWORD='EXAMPLE_PASSWORD' FOR CHANNEL 'group_replication_recovery';
```
* bootstrap GRP on srv 1  
```
mysql> SET GLOBAL group_replication_bootstrap_group=ON;
mysql> START GROUP_REPLICATION;
```   
* now turn group_replication_bootstrap_group off  
``` mysql> SET GLOBAL group_replication_bootstrap_group=OFF; ```  
* verify status of the group - query group members  
``` mysql> SELECT MEMBER_ID, MEMBER_HOST, MEMBER_STATE FROM performance_schema.replication_group_members; ```  
this should return something like this:  
```
+--------------------------------------+-------------+--------------+
| MEMBER_ID                            | MEMBER_HOST | MEMBER_STATE |
+--------------------------------------+-------------+--------------+
| 11111111-40c4-11e9-92b4-7a4c400acda6 | 192.0.2.1   | ONLINE       |
+--------------------------------------+-------------+--------------+
```
* make a test database to make sure it carries over to the other servers later
``` mysql> CREATE DATABASE test_db; ```  
and switch to the database  
``` mysql> USE test_db; ```  
within the db create a test table  
``` mysql> CREATE TABLE test_tbl (employee_id INT PRIMARY KEY, employee_name VARCHAR(30) NOT NULL) Engine = InnoDB; ```  
now confirm the table exists:  
``` mysql> SHOW TABLES; ```  
which should result in something like this:  
```
+----------------------------+
| Tables_in_test_replication |
+----------------------------+
| test_tbl                   |
+----------------------------+
```