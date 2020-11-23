> Installation of MySQL un Ubuntu 20.04 (Focal Fossa)
https://www.scaleway.com/en/docs/installation-of-mysql/

sudo apt remove --autoremove mysql-server mysql-client

sudo rm -Rf /var/lib/mysql

wget https://dev.mysql.com/get/mysql-apt-config_0.8.15-1_all.deb

dpkg -i mysql-apt-config_0.8.15-1_all.deb

apt update

apt install mysql-server mysql-client -y

CREATE DATABASE db1;

use db1;

GRANT ALL PRIVILEGES ON db1.* TO 'root'@'localhost';