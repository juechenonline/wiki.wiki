# yum shell

标签（空格分隔）： CentOS 7

CentOS 7 本地YUM源
---

#!/bin/bash

mkdir /mnt/cdrom

mount /home/CentOS-7-x86_64-DVD-1611.iso /mnt/cdrom/

mkdir /media/CentOS/

cp -rf /mnt/cdrom/* /media/CentOS/

umount /mnt/cdrom/

rm /home/CentOS-7-x86_64-DVD-1611.iso 

sed -i '17c \#       file:\/\/\/media\/cdrom\/' /etc/yum.repos.d/CentOS-Media.repo

sed -i '18c \#       file:\/\/\/media\/cdrecorder\/' /etc/yum.repos.d/CentOS-Media.repo

sed -i 's/^enabled=0/enabled=1/' /etc/yum.repos.d/CentOS-Media.repo

ls /etc/yum.repos.d/

cp /etc/yum.repos.d/CentOS-Base.repo  /etc/yum.repos.d/CentOS-Base.repo.bak

rm /etc/yum.repos.d/CentOS-Base.repo


yum clean all

yum makecache

cat /etc/yum.repos.d/CentOS-Media.repo