> Installation of MySQL un Ubuntu 20.04 (Focal Fossa)
https://www.scaleway.com/en/docs/installation-of-mysql/

sudo apt remove --autoremove mysql-server mysql-client

sudo rm -Rf /var/lib/mysql*

sudo rm -Rf /etc/mysql

wget https://dev.mysql.com/get/mysql-apt-config_0.8.15-1_all.deb

sudo dpkg -i mysql-apt-config_0.8.15-1_all.deb

sudo apt update

sudo apt install mysql-server mysql-client -y

sudo mysql_secure_installation

sudo service mysql start

sudo mysql

mysql> CREATE DATABASE db1;

mysql> use db1;

mysql> GRANT ALL PRIVILEGES ON db1.* TO 'root'@'localhost';

mysql> source {dbname}.sql - import database

mysql> select host, user, password from mysql.user;

mysql> SHOW VARIABLES LIKE 'validate_password%'; - show validate password variables

mysql> set global validate_password_policy = LOW; // look at variables list by command above

sudo mysql --skip-grant-tables --user=root - 