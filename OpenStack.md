------

## 系统版本 ##

RHEL7.2  minimal version 全勾

------
## 参考资料 ##

https://repos.fedorapeople.org/repos/openstack/

http://dl.fedoraproject.org/pub/epel/7Server/x86_64/Packages/c/

http://blog.51cto.com/yuweibing/1981172

http://geek.csdn.net/news/detail/91626

http://www.openstack.cn/?p=3939

http://www.linuxidc.com/Linux/2017-02/140386.htm

http://blog.51cto.com/koumm/1937435

https://www.cnblogs.com/dongdongwq/p/5627532.html

http://tarballs.openstack.org/python-openstackclient/

------

[root@Ansible168 ~]# ifconfig

-bash: ifconfig: command not found

[root@Ansible168 ~]# rpm -ivh /home/net-tools-2.0-0.17.20131004git.el7.x86_64.rpm 

[root@Ansible168 ~]# ifconfig

------

[root@openstack ~]# rpm -ivh /home/wget-1.14-15.el7.x86_64.rpm 

------

[root@Ansible168 ~]# vi /etc/selinux/config 

    SELINUX=permissive

[root@Ansible168 ~]# grep permissive /etc/sysconfig/selinux
 
    SELINUX=permissive

[root@Ansible168 ~]# setenforce 0

------

[root@Ansible168 ~]# systemctl stop firewalld

[root@Ansible168 ~]# systemctl disable firewalld

[root@Ansible168 ~]# systemctl stop NetworkManager

[root@Ansible168 ~]# systemctl disable NetworkManager

------

[root@Ansible168 ~]# hostnamectl set-hostname "openstack.mitaka.com"

[root@Ansible168 ~]# hostname

    openstack.mitaka.com

------

##  升级RPM ##
[root@openstack rpm]# rpm -aq | grep rpm
    rpm-4.11.3-17.el7.x86_64

    rpm-build-libs-4.11.3-17.el7.x86_64

    perl-srpm-macros-1-8.el7.noarch

    rpm-build-4.11.3-17.el7.x86_64

    rpm-libs-4.11.3-17.el7.x86_64

    rpm-python-4.11.3-17.el7.x86_64

    redhat-rpm-config-9.1.0-68.el7.noarch

    rpm-sign-4.11.3-17.el7.x86_64

[root@openstack rpm]# ls

    rpm-4.11.3-25.el7.x86_64.rpm

    rpm-build-4.11.3-25.el7.x86_64.rpm

    rpm-build-libs-4.11.3-25.el7.x86_64.rpm

    rpm-libs-4.11.3-25.el7.x86_64.rpm

    rpm-python-4.11.3-25.el7.x86_64.rpm

    rpm-sign-4.11.3-25.el7.x86_64.rpm

[root@openstack rpm]# rpm -U rpm-python-4.11.3-25.el7.x86_64.rpm rpm-build-4.11.3-25.el7.x86_64.rpm rpm-4.11.3-25.el7.x86_64.rpm rpm-libs-4.11.3-25.el7.x86_64.rpm rpm-build-libs-4.11.3-25.el7.x86_64.rpm  rpm-sign-4.11.3-25.el7.x86_64.rpm 

[root@openstack rpm]# rpm -aq | grep rpm

    rpm-build-libs-4.11.3-25.el7.x86_64

    perl-srpm-macros-1-8.el7.noarch

    rpm-4.11.3-25.el7.x86_64

    rpm-python-4.11.3-25.el7.x86_64

    rpm-sign-4.11.3-25.el7.x86_64

    redhat-rpm-config-9.1.0-68.el7.noarch

    rpm-libs-4.11.3-25.el7.x86_64

    rpm-build-4.11.3-25.el7.x86_64

[root@openstack rpm]# 


------

## RHEL7.2配置网络YUM源 ##

### 1.检查是否安装yum包 ###

[root@openstack ~]# rpm -qa | grep yum
    
    yum-metadata-parser-1.1.4-10.el7.x86_64
    
    yum-rhn-plugin-2.0.1-5.el7.noarch
    
    yum-3.4.3-132.el7.noarch

### 2.删除RHEL7.2自带的yum包【--nodeps 不检查依赖】 ###

[root@openstack ~]# rpm -qa | grep yum | xargs rpm -e --nodeps

[root@openstack ~]# rpm -aq | grep python-iniparse | xargs rpm -e --nodeps

[root@openstack ~]# rpm -aq | grep python-urlgrabber | xargs rpm -e --nodeps
 

### 3.下载163或aliyun等镜像源中的Centos7.2的yum安装包 ###

wget http://mirrors.163.com/centos/7/os/x86_64/Packages/yum-3.4.3-132.el7.centos.0.1.noarch.rpm

wget http://mirrors.163.com/centos/7/os/x86_64/Packages/python-iniparse-0.4-9.el7.noarch.rpm   

wget http://mirrors.163.com/centos/7/os/x86_64/Packages/yum-metadata-parser-1.1.4-10.el7.x86_64.rpm 

wget http://mirrors.163.com/centos/7/os/x86_64/Packages/yum-plugin-fastestmirror-1.1.31-34.el7.noarch.rpm 


wget http://mirrors.aliyun.com/centos/7/os/x86_64/Packages/yum-metadata-parser-1.1.4-10.el7.x86_64.rpm

wget http://mirrors.aliyun.com/centos/7/os/x86_64/Packages/yum-3.4.3-150.el7.centos.noarch.rpm

wget http://mirrors.aliyun.com/centos/7/os/x86_64/Packages/yum-plugin-fastestmirror-1.1.31-40.el7.noarch.rpm

wget http://mirrors.aliyun.com/centos/7/os/x86_64/Packages/yum-utils-1.1.31-40.el7.noarch.rpm

wget http://mirrors.aliyun.com/centos/7/os/x86_64/Packages/python-urlgrabber-3.10-8.el7.noarch.rpm

------

[root@openstack ~]# ls /home/yum/

    python-iniparse-0.4-9.el7.noarch.rpm

    python-urlgrabber-3.10-8.el7.noarch.rpm

    yum-3.4.3-154.el7.centos.noarch.rpm

    yum-metadata-parser-1.1.4-10.el7.x86_64.rpm

    yum-plugin-fastestmirror-1.1.31-42.el7.noarch.rpm

    yum-rhn-plugin-2.0.1-9.el7.noarch.rpm

[root@openstack ~]# rpm -ivh /home/yum/python-urlgrabber-3.10-8.el7.noarch.rpm 

    warning: /home/yum/python-urlgrabber-3.10-8.el7.noarch.rpm: Header V3 RSA/SHA256 Signature, key ID f4a80eb5: NOKEY
	
    Preparing...                          ################################# [100%]
	
    Updating / installing...
	
       1:python-urlgrabber-3.10-8.el7     ################################# [100%]
	   
[root@openstack ~]# rpm -ivh /home/yum/python-iniparse-0.4-9.el7.noarch.rpm 

    warning: /home/yum/python-iniparse-0.4-9.el7.noarch.rpm: Header V3 RSA/SHA256 Signature, key ID f4a80eb5: NOKEY
	
    Preparing...                          ################################# [100%]
	
    Updating / installing...
	
       1:python-iniparse-0.4-9.el7        ################################# [100%]
	   
[root@openstack yum]# rpm -ivh yum-metadata-parser-1.1.4-10.el7.x86_64.rpm yum-3.4.3-154.el7.centos.noarch.rpm yum-plugin-fastestmirror-1.1.31-42.el7.noarch.rpm yum-rhn-plugin-2.0.1-9.el7.noarch.rpm 
    
	warning: yum-metadata-parser-1.1.4-10.el7.x86_64.rpm: Header V3 RSA/SHA256 Signature, key ID f4a80eb5: NOKEY
	
    Preparing...                          ################################# [100%]
	
    Updating / installing...
	
       1:yum-metadata-parser-1.1.4-10.el7 ################################# [ 25%]
	   
       2:yum-plugin-fastestmirror-1.1.31-4################################# [ 50%]
	   
       3:yum-3.4.3-154.el7.centos         ################################# [ 75%]
	   
       4:yum-rhn-plugin-2.0.1-9.el7       ################################# [100%]
	   
[root@openstack yum]#

------ 
wget http://mirrors.163.com/.help/CentOS7-Base-163.repo

[root@openstack ~]# yum clean all

    Loaded plugins: fastestmirror, product-id, search-disabled-repos, subscription-manager

    This system is not registered to Red Hat Subscription Management. You can use subscription-manager to register.

    Cleaning repos: base epel extras updates

    Cleaning up everything

    Maybe you want: rm -rf /var/cache/yum, to also free up space taken by orphaned data from disabled or removed repos

    Cleaning up list of fastest mirrors

[root@openstack ~]# rm -rf /var/cache/yum/

[root@openstack ~]# yum clean all

    Loaded plugins: fastestmirror, product-id, search-disabled-repos, subscription-manager

    This system is not registered to Red Hat Subscription Management. You can use subscription-manager to register.

    Cleaning repos: base epel extras updates

    Cleaning up everything

    Maybe you want: rm -rf /var/cache/yum, to also free up space taken by orphaned data from disabled or removed repos

[root@openstack ~]# yum makecache

[root@openstack ~]# yum update -y

------

## 时间同步配置 ##

    95  yum -y install ntp

    96  vi /etc/sysconfig/clock

    97  rm -rf /etc/localtime

    98  ln -s /usr/share/zoneinfo/Asia/Shanghai /etc/localtime

    99  /usr/sbin/ntpdate -u ntp.api.bz

    100  hwclock --systohc

    101  hwclock -w

[root@openstack ~]# vi /etc/rc.d/rc.local

    /usr/sbin/ntpdate -u ntp.api.bz> /dev/null 2>&1; /sbin/hwclock -w

[root@openstack ~]# vi /etc/crontab

    */1 * * * * root /usr/sbin/ntpdate -u ntp.api.bz > /dev/null 2>&1; /sbin/hwclock -w

[root@openstack ~]# tail -f /var/log/cron

------

## 更新系统软件 ##

[root@openstack ~]# yum update -y

------

## 安装OpenStack ##

[rdo连接]https://repos.fedorapeople.org/repos/openstack/

[root@openstack ~]# rpm -ivh /home/rdo-release-ocata-3.noarch.rpm  


先查看下是否存在对应的版本，如不存在，删除换另一个版本

    [root@openstack ~]# rpm -qa | grep rdo

        rdo-release-mitaka-7.noarch

    [root@openstack ~]# rpm -e rdo-release

    [root@openstack ~]# rpm -qa | grep rdo

[root@openstack ~]# yum list | grep openstack-packstack

    openstack-packstack.noarch              1:10.0.1-1.el7           openstack-ocata

    openstack-packstack-doc.noarch          1:10.0.1-1.el7           openstack-ocata

    openstack-packstack-puppet.noarch       1:10.0.1-1.el7           openstack-ocata

[root@openstack ~]# yum install -y openstack-packstack

[root@openstack ~]# packstack --gen-answer-file=/root/answer.txt

[root@openstack ~]# vi /root/answer.txt 

    CONFIG_NTP_SERVERS=<NTP_Server_IP>

    CONFIG_PROVISION_DEMO=n

    CONFIG_KEYSTONE_ADMIN_PW=<password>

    CONFIG_HORIZON_SSL=y

    CONFIG_NAGIOS_INSTALL=n

[root@openstack ~]# packstack --answer-file /root/answer.txt

------



