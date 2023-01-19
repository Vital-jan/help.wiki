ip a - current ip

> connect to remote host:

 ssh root@172.16.114.130

> mount remote host as local folder:

usage:
 sshfs [user@]host:[dir] mountpoint [options]
example:
 sshfs root@172.16.114.130:/ /home/vital/virtual

fusermount -u /home/vital/virtual - unmount

---------------------
bash:
for mount create "mount.sh", executable:
#!/bin/bash

echo "Введите ip сервера для монтирования:"
read server_ip
sshfs root@$server_ip:/ /home/vital/virtual

for unmount create "unmount.sh":
#!/bin/bash

fusermount -u /home/vital/virtual

> Generate ssh key:

 ssh-keygen

 ssh-copy-id vital@192.168.88.10