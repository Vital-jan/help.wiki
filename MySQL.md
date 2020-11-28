> mysql install:

the best is install LAMP server (php, mysql, apache):

sudo apt-get update

sudo apt-get install lamp-server^

> after mysql installed:

sudo mysql_secure_installation

sudo service mysql start

sudo mysql


>============================================

look for users and hosts:

mysql> select user, host, plugin from mysql.user;

 // if plugin of "root" user = "auth_socket":

mysql> USE mysql;

mysql> UPDATE user SET plugin='mysql_native_password' WHERE User='root';

mysql> FLUSH PRIVILEGES;

mysql> exit;

$ sudo service mysql restart

>=======================

mysql> CREATE DATABASE db1;

mysql> use {dbname};

mysql> GRANT ALL PRIVILEGES ON {dbname}.* TO 'root'@'localhost';

mysql> source {sqlfilename}.sql - import database

>==================================================

password validation options:

mysql> SHOW VARIABLES LIKE 'validate_password%'; - show validate password variables

mysql> set global validate_password_policy = LOW; // look at variables list by command above

//=================================

> DBeaver error: MySQL Public Key Retrieval is not allowed

To change the settings on Dbeaver:

1) Right click your connection, choose "Edit Connection"

2) On the "Connection settings" screen (main screen) click on "Edit Driver Settings"

3) Click on "Connection properties"

4) Right click the "user properties" area and choose "Add new property"

5) Add two properties: "useSSL" and "allowPublicKeyRetrieval"

6) Set their values to  "false" and "true" by double clicking on the "value" column