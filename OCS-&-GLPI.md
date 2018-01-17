------
## 参考资料 ##

http://rpms.famillecollet.com/enterprise/7/remi/x86_64/

http://mirrors.sohu.com/centos/7/os/x86_64/Packages/

http://rpm.pbone.net/index.php3/stat/4/idpl/40733237/dir/centos_7/com/perl-Crypt-SSLeay-0.64-5.el7.x86_64.rpm.html

http://search.cpan.org/~akreal/Proc-Daemon-0.22/

http://dl.fedoraproject.org/pub/epel/7/x86_64/

[开源资产管理软件-GLPI（9.13）操作手册](http://www.mamicode.com/info-detail-1885758.html)


https://www.cnblogs.com/maxtgood/p/6143953.html


https://github.com/PluginsOCSInventory-NG/vmware-vcenter

------

## 删除多余的账户ocs ##

[root@ocsng-server ~]# history

    1  cat /etc/passwd

    2  vi /etc/passwd

    3  userdel -r ocs

    4  cat /etc/passwd

    5  logout

    6  cname

------

## 关闭防火墙 ##

    7  vi /etc/selinux/config 

    SELINUX=disabled

    9  setenforce 0

    15  systemctl status iptables.service

------

## 配置网络IP ##

### 1）安装ifconfig命令 ###

rpm -ivh /home/net-tools-2.0-0.17.20131004git.el7.x86_64.rpm

### 2)配置IP地址 ###

[root@Ansible168 ~]# cat /etc/sysconfig/network-scripts/ifcfg-eth0 
    
    TYPE=Ethernet
    
    BOOTPROTO=none
    
    DEFROUTE=yes
    
    IPV4_FAILURE_FATAL=no
    
    IPV6INIT=yes
    
    IPV6_AUTOCONF=yes
    
    IPV6_DEFROUTE=yes
    
    IPV6_FAILURE_FATAL=no
    
    NAME=eth0
    
    UUID=0abd378f-c76d-4988-ac9f-a2cd3773a64a
    
    DEVICE=eth0
    
    ONBOOT=yes
    
    IPADDR=172.25.25.168
    
    PREFIX=24
    
    GATEWAY=172.25.25.254
    
    DNS1=172.25.25.200
    
    IPV6_PEERDNS=yes
    
    IPV6_PEERROUTES=yes
    
    IPV6_PRIVACY=no

------

## 配置本地YUM源-方法1 ##

   18  mkdir /media/cdrom

   21  mount -t iso9660 -o loop /home/CentOS-7-x86_64-DVD-1611.iso  /media/cdrom

   22  ls  /media/cdrom

   23  vi /etc/fstab

    /home/CentOS-7-x86_64-DVD-1611.iso  /media/cdrom   iso9660    defaults,ro,loop  0 0

   24  cat /etc/fstab

   55  cd /etc/yum.repos.d

   58  mv CentOS-Base.repo CentOS-Base.repo.bak

   60  vi CentOS-Media.repo 

[root@ocsng-server yum.repos.d]# cat CentOS-Media.repo 

    #yum --disablerepo=\* --enablerepo=c7-media [command]

    [c7-media]

    name=CentOS-$releasever - Media

    baseurl=file:///media/cdrom/

           #file:///media/cdrom/

           #file:///media/cdrecorder/

    gpgcheck=1

    enabled=1

    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

[root@ocsng-server yum.repos.d]# cat CentOS-Media.repo 

   69  yum clean all

   70  yum makecache  

------ 

## 配置本地YUM源-方法2 ##
### 1. 加载 CentOS的ISO镜像并挂载：

mount /media/files/CentOS-7-x86_64-DVD-1611.iso /mnt/cdrom/

### 2. 新建CentOS目录并把光盘上的文件复制到该目录下：

[root@localhost files]# mkdir /media/CentOS/

[root@localhost files]# cp -fr /mnt/cdrom/*  /media/CentOS/

### 3. 修改yum配置文件：

[root@localhost /]# vi /etc/yum.repos.d/CentOS-Media.repo

    #yum --disablerepo=\* --enablerepo=c7-media [command]

    [c7-media]

    name=CentOS-$releasever - Media

    baseurl=file:///media/CentOS/      -->这一行改成前边我们新建的CentOS目录

            #file:///media/cdrom/            -->这一行加#号注释掉

            #file:///media/cdrecorder/    -->这一行加#号注释掉

     gpgcheck=1

    enabled=1                                  -->这一行把0改成1来启用源

    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7

### 4. 卸载镜像：

[root@localhost /]# umount /mnt/cdrom/

### 5. Tips:

###如果要想单独只使用这个本地源就需要打这个命令了：

yum --disablerepo="*" --enablerepo=c7-media

###例如用这个本地源随便安装一个软件 “zsh.x86_64”

[root@localhost ~]# yum --disablerepo="*" --enablerepo=c7-media install zsh   -->这段 --disablerepo="*"  也可以不用输

------

## 安装OCSInventory ##

   78  hostnamectl set-hostname ocsng-server --static

   79  hostname

   80  systemctl stop firewalld.service

   81  systemctl disable firewalld.service

   82  systemctl stop NetworkManager.service

   83  systemctl disable NetworkManager.service

   84  cat /etc/selinux/config 

   85 echo '10.76.122.87 '' hostname' >> /etc/hosts

   86  cat /etc/hosts

   87  reboot

   90  yum install -y --disablerepo=\* --enablerepo=c7-media net-tools nfs-utils wget mariadb mariadb-server httpd php lrzsz

   91  systemctl start mariadb.service

   92  systemctl enable mariadb.service

   93  systemctl start httpd.service

   94  systemctl enable httpd.service

   95  reboot

   96  mysql_secure_installation

  Enter current password for root (enter for none):

  Set root password? [Y/n] Y

  New password: dpbg123.

  Re-enter new password: dpbg123.

  Remove anonymous users? [Y/n] Y

  Disallow root login remotely? [Y/n] n

  Remove test database and access to it? [Y/n] Y

  Reload privilege tables now? [Y/n] Y

   97  cat << eof > /tmp/createocsdb.sql

   98  CREATE USER 'ocs'@'localhost' IDENTIFIED BY 'ocs';

   99  create database ocsweb CHARACTER SET utf8 COLLATE utf8_unicode_ci;

  100  grant all on ocsweb.* to 'ocs'@'localhost';

  101  CREATE USER 'glpi'@'localhost' IDENTIFIED BY 'glpi';

  102  create database glpi CHARACTER SET utf8 COLLATE utf8_unicode_ci;

  103  grant all on glpi.* to 'glpi'@'localhost';

  104  eof

  105  mysql -u root -p < /tmp/createocsdb.sql

  Enter password: dpbg123.

  106  yum install -y --disablerepo=\* --enablerepo=c7-media mod_perl perl-XML-Simple perl-Compress-Zlib perl-DBI perl-DBD-MySQL perl-Apache-DBI perl-Net-IP perl-SOAP-Lite php-pecl-zip php-mysql php-devel zlib-devel php-pear php-gd gcc php-mbstring

  145  yum install -y perl*

  146  yum install -y  pcre-devel-8.32-17.el7.x86_64.rpm  mod_perl-2.0.10-2.el7.x86_64.rpm perl-Apache-DBI-1.12-2.el7.ocs.noarch.rpm perl-Net-IP-1.26-4.el7.noarch.rpm perl-SOAP-Lite-1.10-1.el7.noarch.rpm php-devel-5.4.16-42.el7.x86_64.rpm  php-mbstring-5.4.16-42.el7.x86_64.rpm  

  152  yum list installed | grep  pcre*

  153  yum list installed | grep  mod_

  154  yum list installed | grep perl-A*

  155  yum list installed | grep perl-Net-*

  156  yum list installed | grep perl-SOAP-

  158  yum list installed | grep php-devel

  160  yum list installed | grep perl-Net-*

  162  yum list installed | grep php-mb

  163  reboot

  164  history

  168  tar -zxvf  /home/server/OCSNG_UNIX_SERVER-2.3.1.tar.gz 

[root@ocsng-server ~]# cd OCSNG_UNIX_SERVER-2.3.1/

[root@ocsng-server OCSNG_UNIX_SERVER-2.3.1]# ls

    Apache  binutils  dtd  etc  INSTALL  LICENSE  ocsreports  README.md  setup.sh

[root@ocsng-server OCSNG_UNIX_SERVER-2.3.1]# sh setup.sh 

    ###如果要默认,就直接按Enter;否则手动输入指定###

    Do you wish to continue ([y]/n)?y

    Which host is running database server [localhost] ?localhost

    which port is running database server [3306] ?

    Where is Apache daemon binary [/usr/sbin/httpd] ?/usr/sbin/httpd

    Where is Apache main configuration file [/etc/httpd/conf/httpd.conf] ?

    Which user account is running Apache web server [apache] ?

    Which user group is running Apache web server [apache] ?

    Where is Apache Include configuration directory [/etc/httpd/conf.d] ?

    Where is PERL Intrepreter binary [/usr/bin/perl] ?/usr/bin/perl

    Do you wish to setup Communication server on this computer ([y]/n)?y

    Where to put Communication server log directory [/var/log/ocsinventory-server] ?/var/log/ocsinventory-server

    Where to put Communication server plugins configuration files [/etc/ocsinventory-server/plugins] ?

    Where to put Communication server plugins Perl modules files [/etc/ocsinventory-server/perl] ?

    Do you allow Setup renaming Communication Server Apache configuration file to 'z-ocsinventory-server.conf' ([y]/n) ?y

    Do you wish to setup Administration Server (Web Administration Console)on this computer ([y]/n)?y

    Do you wish to continue ([y]/n)?y

    Where to copy Administration Server static files for PHP Web Console[/usr/share/ocsinventory-reports] ?

    Where to create writable/cache directories for deployment packages,administration console logs, IPDiscover and SNMP [/var/lib/ocsinventory-reports] ?

  172  cat -n /etc/httpd/conf.d/z-ocsinventory-server.conf 

       PerlSetEnv OCS_DB_NAME ocsweb

       PerlSetEnv OCS_DB_LOCAL ocsweb

       PerlSetEnv OCS_DB_USER ocs

       PerlSetVar OCS_DB_PWD ocs

  173  systemctl restart httpd.service

  176  cat -n /etc/php.ini | more

  177  sed -i 's/post_max_size = 8M/post_max_size = 200M/' /etc/php.ini 

  179  sed -i 's/upload_max_filesize = 2M/upload_max_filesize = 200M/' /etc/php.ini

  180  sed -i 's/;date.timezone =/date.timezone = Asia\/Shanghai/' /etc/php.ini

  181  cat -n /etc/php.ini |more

  182  systemctl restart httpd.service



### 浏览器访问 ###

http://10.76.122.87/ocsreports

ocs

ocs

ocsweb

ocsweb

admin

admin

------

## OCS繁体汉化：把tchinese文件夹整个拷贝不去 ##

[root@ocsng-server server]#  mv lang_config.txt tchinese /usr/share/ocsinventory-reports/ocsreports/plugins/language/

[root@ocsng-server server]# ls /usr/share/ocsinventory-reports/ocsreports/plugins/language/tchinese/

tchinese.png  tchinese.txt

[root@ocsng-server server]# cat /usr/share/ocsinventory-reports/ocsreports/plugins/language/lang_config.txt 

<ORDER>

......

......

tchinese

</ORDER>

<LBL>

......

......

tchinese:tchinese

</LBL>

[root@ocsng-server server]# systemctl restart httpd.service

------

## 安装GLPI ##

  209  tar -zxvf glpi-9.1.6.tgz 

  210  mv glpi /var/www/html/

  213  chown -R apache:apache /var/www/html/glpi/

  223  tar -zxvf glpi-ocsinventoryng-1.3.3.tar.gz 

  224  mv ocsinventoryng /var/www/html/glpi/plugins/

  228  chown -R apache:apache  /var/www/html/glpi/plugins/ocsinventoryng/

  229  cat <<EOF> /etc/httpd/conf.d/glpi.conf

<Directory "/var/www/html/glpi">

AllowOverride All

</Directory>

EOF

  231  systemctl restart httpd.service

  232  yum list installed | grep ldap*

  236  yum list  | grep imap*

  243  rpm -ivh libc-client-2007f-16.el7.x86_64.rpm

  244  rpm -ivh php-xml-5.4.16-42.el7.x86_64.rpm php-xmlrpc-5.4.16-42.el7.x86_64.rpm 

  245  rpm -ivh php-imap-5.4.16-7.el7.x86_64.rpm php-ldap-5.4.16-42.el7.x86_64.rpm  

  260  tar -zxvf zendopcache-7.0.5.tgz 

  261  cd zendopcache-7.0.5/

  263  cat README 

  264  phpize

  268  find / -name php-config

  277  ./configure --with-php-config=/usr/bin/php-config

  278  make &&make install

  279  make test

  291  find / -name "opcache.so"

  292  echo 'zend_extension=/usr/lib64/php/modules/opcache.so' >> /etc/php.ini

  294  echo 'opcache.memory_consumption=128'  >> /etc/php.ini

  295  echo 'echo 'opcache.interned_strings_buffer=8'  >> /etc/php.ini

  296  echo 'opcache.interned_strings_buffer=8'  >> /etc/php.ini

  297  echo 'opcache.max_accelerated_files=4000'  >> /etc/php.ini

  298  echo 'opcache.revalidate_freq=60'  >> /etc/php.ini

  299  echo 'opcache.fast_shutdown=1'  >> /etc/php.ini

  300  echo 'opcache.enable_cli=1'  >> /etc/php.ini

  302  echo 'opcache.save_comments=0'  >> /etc/php.ini

  303  echo 'opcache.enable_file_override=1'  >> /etc/php.ini

  304  cat  /etc/php.ini

  308  systemctl restart httpd.service

   

  326  tar -zxvf apcu-4.0.11.tgz 

  327  cd apcu-4.0.11/

  329  phpize

  330  ./configure --enable-apcu --enable-apcu-debug --with-php-config=/usr/bin/php-config

  331  make && make install

  334  make test

  343  echo 'extension=/usr/lib64/php/modules/apcu.so' >> /etc/php.ini

  344  echo 'apc.enabled=1' >> /etc/php.ini

  345  echo 'apc.shm_segments=1 ' >> /etc/php.ini

  346  echo 'apc.shm_size=128M' >> /etc/php.ini

  347  echo 'apc.ttl=7200' >> /etc/php.ini

  348  echo 'apc.enable_cli=1' >> /etc/php.ini

  349  echo 'apc.serializer=php' >> /etc/php.ini

  352  cat  /etc/php.ini

  353  systemctl restart httpd.service



  354  chmod 744 /var/www/html/glpi/plugins/ocsinventoryng/scripts/ocsng_fullsync.sh

  356  sudo -u apache /var/www/html/glpi/plugins/ocsinventoryng/scripts/ocsng_fullsync.sh --thread_nbr=2 --server_id=1

  365  systemctl restart httpd.service

  366  history



##########################################################################################

安装服务器端agend

[root@ocsng-server sagend]# 

  372  systemctl restart httpd.service

  378  yum install nmap.x86_64 

  450  rpm -ivh libx86-1.1-15.el7.remi.x86_64.rpm

  450  rpm -ivh libx86-devel-1.1-15.el7.remi.x86_64.rpm 

  451  rpm -ivh monitor-edid-3.0-6.el7.remi.x86_64.rpm 

  461  rpm -ivh perl-Proc-ProcessTable-0.48-1.el7.x86_64.rpm 

  462  rpm -ivh perl-Proc-Daemon-0.19-1.el7.noarch.rpm 

  463  rpm -ivh perl-Ocsinventory-Agent-2.1.1-1.el7.remi.noarch.rpm

  464  rpm -ivh ocsinventory-agent-2.1.1-1.el7.remi.x86_64.rpm 

  465  cat /etc/ocsinventory/ocsinventory-agent.cfg 

  466  vi /etc/ocsinventory/ocsinventory-agent.cfg

      # 

      # OCS Inventory "Unix Unified Agent" Configuration File

      #

      # options used by cron job overides this (see /etc/sysconfig/ocsinventory-agent)

      #



      # Server URL, unconmment if needed

      server = 10.76.122.87

      #local = /var/lib/ocsinventory-agent



      # Administrative TAG (optional, must be filed before first inventory)

      tag = Ocsng-server.122.87



      # How to log, can be File,Stderr,Syslog

      #logger = Stderr

      #logfile = /var/log/ocsinventory-agent/ocsinventory-agent.log


   

  470  systemctl restart httpd.service

  476  ocsinventory-agent --debug

  477  history

[root@ocsng-server ~]#



http://10.76.122.87/glpi/

glpi

glpi

------

## 删除或重命名以下文件 ##
  358  find / -name install.php

  360  rm /usr/share/ocsinventory-reports/ocsreports/install.php

  364  rm /var/www/html/glpi/install/install.php

  365  systemctl restart httpd.service

------

## 手动安装OCS Agend客户端 ##


------

## 部署工具批量安装OCS Agend客户端（域或工作组环境） ##

    1.Agent客户端程序: OCSNG-Windows-Agent-2.1.1.1-Client.zip(包含5个VBS文件: security.vbs/listprinters.vbs/services.vbs/uptime.vbs/winupdate.vbs)  
  
    2.批量部署工具: OCSNG-Agent-Deploy-Tool-2.3.zip 和 PSTools里的psexec.exe。

    3.用法: 可以装在Windows上，不一定要装在服务器上。部署时，应设置域管理员账号及密码（域），或者设置administrator（工作组）。

    4.优点:可以强制推送，覆盖原来的设置，不用重启，立即生效。

### 设置OCSNG部署工具 ###

    1.安装好部署工具后，运行。接着设置Options,在Windows sysinternals Psexec Tools 中找到psexec.exe路径；在putty那栏，也可放个putty工具，可选；第三个，可选。

    2.接着设置Windows Agent，设置要部署的主机的IP或主机名，Next。

    3.在Agent's Setup file里输入程序的路径: D:\OCS-NG-Windows-Agent-Setup.exe

    4.在Plugins to copy 中输入要复制到目标主机上的文件:5个vbs文件。

    5.勾选2个: Enable verbose log 和  Force inventory just after setup，下一步。

    6.如果是域环境的主机，就输入域管理员；如果是工作组，则输入administrator，下一步。

    7.Bandwidth usage 可根据网络环境设置，本次设置8个同时进行。

### 制作待批量安装的IP.CSV文件 ###

    IP address

    192.168.2.179

    192.168.2.186

    192.168.2.39

### ocs_reports.ps1:提前从OCS_SERVER导出的PC信息 ###

    $ocs_info = Get-Content D:\export.csv -Encoding UTF8

    foreach($i in $ocs_info){(($i.Split(";")).get(7) +"            "+($i.Split(";")).get(2)) >> d:\ocs_reports.txt}

------

## AD域策略批量部署OCS Agend 2.1.1.1客户端 ##

### 1.工具准备 ###



### 2.策略部署 ###

1） 在AD中创建TestOU

2） 在AD Server上的群组原则策略，右键新增TY-OCS-TEST119策略

3） 在该页面找到AD中创建的TestOU群组，右键连接到现有GPO，选择TY-OCS-TEST119

4） 右键TestOU下的TY-OCS-TEST119，编辑

5） 选择“详细信息”，看唯一识别码，接着找到：C:\Windows\SYSVOL\sysvol\域名\Policies\唯一识别码\Machine\scripts\Startup,把该策略所需的软件或脚本拷贝到此处(OcsLogon.exe和OcsPackage.exe)

6） 接第4步，依次点开：电脑设定 -- Windows设定 -- 指令码 -- 启动，在指令码选项卡 -- 新增 -- 指令码名称：OcsLogon.exe --指令码参数：/PACKAGER  /GPO  /DEPOLY=2.1.1.1 /SERVER=http://OCS服务器的IP/ocsinventory

7） 确定后，稍等片刻，刷新。

8） 在AD中把需要测试的PC移动到TESTOU，需要重启才能生效，故服务器谨慎！！！

-------



