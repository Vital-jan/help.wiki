> Type any one of the following command to find os name and version in Linux:

 cat /etc/os-release
 lsb_release -a
 hostnamectl

> Type the following command to find Linux kernel version:
uname -r


> Звільнити заблокований порт:
 sudo netstat -ntulp - показати стан портів (див. PID/Program name)
 kill -9 <PID> - зупинити процесс
 або:
 lsof -i tcp:3000 - показати процеси
 kill -9 {process id}

> Utils:
sudo apt install laptop-mode-tools
sudo apt install gnome-tweaks - advanced options
apt install powertop

> pc drives test
apt install inxi
inxi -Fzx

> wifi autodisconnect:

iwconfig
sudo iwconfig wlo1 power off - power management off
ifconfig
sudo ifconfig wlo1 down
sudo ifconfig wlo1 up

sudo modprobe iwlwifi 11n_disable=1 - fix wifi autodisable

sudo lmt-config-gui


sudo apt-get install tlp powertop
sudo tlp start

> remove unused packages (?)
sudo apt autoremove

> какому именно пакету принадлежит тот или иной файл
dpkg -S /полный/путь/к/файлу

> создать symlink («ссылку-синоним»)
sudo ln -s python2.7 /usr/local/bin/python
which python

> kernel version of ubuntu:
sudo uname -a

>iconv -f WINDOWS-1251 -t UTF-8 -o output_file input_file - convert file between codepages


head -n15 output_file.txt - output file to console (n lines)


more output_file.txt - output file to console in viewport borders

> ip address (local):
ip addr show
> ip address (remote):
wget -qO - eth0.me
alias getip="wget -qO - eth0.me"

>log output:
journalctl -f -u NetworkManager

>Network manager:
nm
>Network manager text interface:
nmtui