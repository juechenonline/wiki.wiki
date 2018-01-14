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

[root@Ansible168 ~]# vi /etc/selinux/config 

# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
SELINUX=permissive
# SELINUXTYPE= can take one of three two values:
#     targeted - Targeted processes are protected,
#     minimum - Modification of targeted policy. Only selected processes are protected. 
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted 

[root@Ansible168 ~]# grep permissive /etc/sysconfig/selinux
    #     permissive - SELinux prints warnings instead of enforcing.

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









