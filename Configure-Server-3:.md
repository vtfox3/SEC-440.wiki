edit the config file  
``` sudo vim /etc/mysql/my.cnf ```  
paste this at the end of the file, replace **10.0.5.105** with the address of server 3, **5.103** and **5.104** with server 1 and 2 respectively, and **loose-group_replication_group_name** with the UUID you noted earlier:  
``` 
[mysqld]

server_id=3 
bind-address=0.0.0.0
gtid_mode=ON 
enforce_gtid_consistency=ON
binlog_checksum=NONE

plugin_load_add='group_replication.so'
group_replication_single_primary_mode=OFF
loose-group_replication_group_name="00000000-1111-2222-3333-444444444444"
loose-group_replication_start_on_boot=OFF
loose-group_replication_local_address= "10.0.5.105:33061"
loose-group_replication_group_seeds="10.0.5.103:33061, 10.0.5.104:33061, 10.0.5.105:33061"
loose-group_replication_bootstrap_group=OFF
report_host=10.0.5.105
```
save and close  
* restart mysql server to apply changes  
``` sudo service mysql restart ```  
login to mysql on server 3  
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
* start group replication:  
``` mysql> START GROUP_REPLICATION; ```  
* verify status of the group - query group members  
``` mysql> SELECT MEMBER_ID, MEMBER_HOST, MEMBER_STATE FROM performance_schema.replication_group_members; ```  
this should return something like this:  
```
+--------------------------------------+-------------+--------------+
| MEMBER_ID                            | MEMBER_HOST | MEMBER_STATE |
+--------------------------------------+-------------+--------------+
| 11111111-40c4-11e9-92b4-7a4c400acda6 | 10.0.5.103  | ONLINE        |
| 22222222-40c4-11e9-92b4-7a4c400acda6 | 10.0.5.104  | ONLINE        |
| 33333333-40c4-11e9-92b4-7a4c400acda6 | 10.0.5.105  | ONLINE        |
+--------------------------------------+-------------+--------------+
```
* verify server 3 has replicated the test database
``` mysql> SHOW databases; ```  
which should return something like this:   
```
+--------------------+
| Database           |
+--------------------+
| test_db            |
+--------------------+
``` 
* confirm the test table also exists on srv 3  
```
mysql> SHOW TABLES;

+----------------------------+
| Tables_in_test_replication |
+----------------------------+
| test_tbl                   |
+----------------------------+
```