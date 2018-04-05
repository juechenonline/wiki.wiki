# 一、LNMP环境

OS：rhel-server-6.7-x86_64-dvd.iso
Mysql：mysql-community-server-5.7.18-1.el6.x86_64
Nginx：nginx-1.12.0.tar.gz
PHP：php-7.0.19.tar.gz
Zabbix：zabbix-web-mysql-3.4.7-1.el6.noarch
注：Mysql和Zabbix使用RPM包安装。

###############################################################################################################################################
# 二、Linux系统安装及YUM源配置

注-參考資料：
RHEL 6.5系统安装配置图解教程(rhel-server-6.5)
http://www.jb51.net/os/128752.html

###############################################################################################################################################
# 三、关闭防火墙：selinux和iptables

[root@LocalHost ~]# vi /etc/selinux/config 
SELINUX=disabled 
[root@LocalHost ~]# setenforce 0
[root@LocalHost ~]# service iptables status
[root@LocalHost ~]# service iptables stop
[root@LocalHost ~]# service iptables status
[root@LocalHost ~]# chkconfig |grep iptables
[root@LocalHost ~]# chkconfig iptables off    #开/on
[root@LocalHost ~]# chkconfig |grep iptables

注-常用命令：
[root@LocalHost ~]# chkconfig
chkconfig -del iptables 
chkconfig -add iptables
netstat –ano
netstat –ntlp
ps -ef | grep zabbix

###############################################################################################################################################
# 四、配置IP：

[root@LocalHost2 ~]# vi /etc/sysconfig/network-scripts/ifcfg-eth0
DEVICE=eth0
TYPE=Ethernet
ONBOOT=yes
NM_CONTROLLED=yes
BOOTPROTO=none
HWADDR=00:00:5D:00:00:10
IPADDR=192.168.1.168
PREFIX=23
GATEWAY=192.168.1.1
DNS1=192.168.1.254
DEFROUTE=yes
IPV4_FAILURE_FATAL=yes
IPV6INIT=no
NAME="System eth0"
[root@LocalHost ~]# cat /etc/sysconfig/network-scripts/ifcfg-eth0
#
# 五、本地YUM源配置

注-挂载系统镜像文件：
mkdir -p /media/cdrom   #新建镜像文件挂载目录
cd /usr/local/src    #进入系统镜像文件存放目录
ls   #列出目录文件，可以看到刚刚上传的系统镜像文件
mount -t iso9660 -o loop /usr/local/src/rhel-server-6.7-x86_64-dvd.iso  /media/cdrom   #挂载系统镜像
cd  /media/cdrom  #进入挂载目录，使用ls命令可以看到已经有文件存在了
备注：umount  /media/cdrom  #卸载系统镜像

注-设置开机自动挂载系统镜像文件：
vi /etc/fstab   #添加以下代码。实现开机自动挂载
/usr/local/src/rhel-server-6.7-x86_64-dvd.iso  /media/cdrom   iso9660    defaults,ro,loop  0 0
:wq! #保存退出

注-配置本地yum源：
cd /etc/yum.repos.d/   #进入yum配置目录
touch  rhel-media.repo   #建立yum配置文件
vi  rhel-media.repo   #编辑配置文件，添加以下内容
[rhel-media]
name=Red Hat Enterprise Linux 6.7   #自定义名称
baseurl=file:///media/cdrom #本地光盘挂载路径
enabled=1   #启用yum源，0为不启用，1为启用
gpgcheck=1  #检查GPG-KEY，0为不检查，1为检查
gpgkey=file:///media/cdrom/RPM-GPG-KEY-redhat-release   #GPG-KEY路径
:wq! #保存退出

注-使用yum命令自动安装软件：
yum clean all   #清除yum缓存
yum makecache  #缓存本地yum源中的软件包信息
yum update   #全部更新

###############################################################################################################################################
# 六、安装依赖包

RPM包：http://mirrors.hust.edu.cn/epel/6/x86_64/
http://distfiles.macports.org/gnutls/
http://mirrors.163.com/centos/7.3.1611/os/x86_64/Packages/


注-MySQL必须安装的依赖关系有：[-y,即安装过程自动选择yes]
[root@LocalHost ~]# yum -y install libaio.x86_64 numactl.x86_64

注-Nginx必须安装的依赖关系有：
[root@LocalHost ~]# yum -y install gcc gcc-c++ pcre-devel zlib-devel openssl-devel

注-PHP必须安装的依赖关系有：
[root@LocalHost PHPDEPEN]# rpm -ivh mhash-0.9.9.9-3.el6.x86_64.rpm libmcrypt-2.5.8-9.el6.x86_64.rpm libmcrypt-devel-2.5.8-9.el6
.x86_64.rpm mcrypt-2.6.8-10.el6.x86_64.rpm mhash-devel-0.9.9.9-3.el6.x86_64.rpm 
[root@LocalHost ~]# yum -y install libxml2-devel bzip2-devel libcurl-devel libjpeg-turbo-devel libpng-devel freetype-devel gmp-devel readline-devel libxslt-devel

注-Zabbix必须安装的依赖关系有：
[root@LocalHost ~]# rpm -ivh fping-2.4b2-16.el6.x86_64.rpm iksemel-1.4-2.el6.x86_64.rpm 
[root@LocalHost ~]# yum -y install OpenIPMI.x86_64 OpenIPMI-libs.x86_64 unixODBC.x86_64 unixODBC-devel.x86_64 dejavu-sans-fonts.noarch  

##############################################################################################################################################
###############################################################################################################################################
# 七、使用RPM包安装MySQL
#####################################################################
注-参考资料：
http://www.iyunv.com/thread-284244-1-1.html
https://dev.mysql.com/doc/refman/5.7/en/installing-source-distribution.html
https://zhidao.baidu.com/question/1797157078118965787.html
http://www.jb51.net/article/45848.htm
http://www.mobile-open.com/2016/926092.html
http://jingyan.baidu.com/article/93f9803f010d8fe0e56f555e.html
Linux下安装mysql的三种方法：rpm包安装、yum安装、源码包安装
搭建阿里云lnmp环境 (centos7+nginx+MySQL5.7.9+PHP7)
#####################################################################
注-卸载系统自动的MySQL：
[root@TY-SMTEST119 ~]# yum list installed | grep mysql
[root@TY-SMTEST119 ~]# yum remove mysqlXXX
[root@TY-CheckStaticIP ~]# yum list installed | grep mysql/maria
[root@TY-CheckStaticIP ~]# rpm -qa | grep -i mysql*/maria*
[root@TY-CheckStaticIP ~]# yum remove mysqlXXX/mariaXXX
[root@TY-CheckStaticIP ~]# rpm -e --nodeps mysqlXXX/mariaXXX

[root@TY-STATICIP ~]# rpm -qa | grep mysql
mysql-devel-5.1.73-5.el6_6.x86_64
php-mysql-5.3.3-40.el6_6.x86_64
mysql-5.1.73-5.el6_6.x86_64
mod_auth_mysql-3.0.0-11.el6_0.1.x86_64
qt-mysql-4.6.2-28.el6_5.x86_64
mysql-libs-5.1.73-5.el6_6.x86_64
mysql-server-5.1.73-5.el6_6.x86_64
dovecot-mysql-2.0.9-19.el6.x86_64
rsyslog-mysql-5.8.10-10.el6_6.x86_64
[root@TY-STATICIP ~]# yum remove mysql*
[root@TY-STATICIP ~]# rpm -qa | grep mysql
#####################################################################
注-源码包安装需要提前创建，RPM包安装默认自动创建。未验证
[root@TY-STATICIP ~]# userdel -r mysql
[root@TY-STATICIP ~]# groupadd mysql
[root@TY-STATICIP ~]# useradd -r -g mysql -s /bin/false mysql
#####################################################################
[root@TY-CheckStaticIP ~]# yum -y install /home/MYSQL5.7.18/mysql-community-{common,libs,libs-compat,devel,client,server}-*
#####################################################################
注-卸载：
[root@TY-SMTEST119 ~]# rpm -e [–nodeps] mysql-community-server-5.7.18-1.el6.x86_64
或者
[root@TY-SMTEST119 ~]# yum remove mysql-community-server-5.7.18-1.el6.x86_64
#####################################################################
注-查看安装结果：
[root@TY-SMTEST119 LinuxS]# rpm -qa | grep mysql
或者
[root@TY-SMTEST119 ~]# yum list installed | grep mysql
#####################################################################
注-修改MySQL配置文件：
[root@TY-SMTEST119 ~]# vi /etc/my.cnf
character-set-server=utf8
init_connect='SET NAMES utf8'
#####################################################################
注-如果初始化失败，先删除[rm -rf /var/lib/mysql]数据目录(默认的)
[root@TY-CheckStaticIP ~]# rm -rf /var/lib/mysql
[root@TY-CheckStaticIP ~]# /usr/sbin/mysqld --initialize --user=mysql
#####################################################################
注-查看版本
[root@TY-CheckStaticIP ~]# which mysql
/usr/bin/mysql
[root@TY-CheckStaticIP ~]# /usr/bin/mysql --version
#####################################################################
注-一般都自动把mysql的数据目录设置成mysql:mysql，如果没有，则手动设置，-R即包括其下所有都改

[root@TY-STATICIP ~]# ll /var/lib/mysql
[root@TY-CheckStaticIP ~]# chown -R mysql:mysql  /var/lib/mysql

#####################################################################
注-查看Mysql 初始密码：
[root@TY-STATICIP ~]# grep 'temporary password' /var/log/mysqld.log
2018-03-03T15:55:09.510366Z 1 [Note] A temporary password is generated for root@localhost: n&KziNw#)3X&

#####################################################################
注-启动Mysql服务：
[root@TY-STATICIP ~]# chkconfig | grep mysqld
[root@TY-STATICIP ~]# chkconfig --add mysqld
[root@TY-SMTEST119 ~]# chkconfig mysqld on  #添加到开机启动菜单，关闭/off
[root@TY-SMTEST119 ~]# service mysqld status
[root@TY-SMTEST119 ~]# service mysqld start
[root@TY-SMTEST119 ~]# service mysqld status

/etc/init.d/mysqld [stop/start/restart/status]

#####################################################################
[root@TY-CheckStaticIP ~]# mysql -uroot -p
Enter password: n&KziNw#)3X&

mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass4!';
或者
mysql> set password for 'root'@'localhost'=password('MyNewPass4!');
mysql>flush privileges; #刷新系统权限
mysql> show variables like '%character%'; #查看字符编码策略
mysql> quit;
#####################################################################
注：命令后面一定要跟分号；
mysql> show variables like '%password%'; #查看密码策略
如不需密码策略，在/etc/my.cnf文件中添加即可：
validate_password = off


mysql> show create database zabbix;
mysql> show create table graphs;

mysql>show databases;                #显示所有数据库
mysql>use mysql;                     #访问mysql实例
mysql>show tables;                   #显示mysql实例中的表
mysql>select host, user from user;       #查看user表中的数据

############################
注-关闭防火墙或添加3306端口规则

注意：增加的开放3306端口的语句一定要在icmp-host-prohibited之前
[root@TY-STATICIP ~]# vi /etc/sysconfig/iptables
    -A INPUT -m state --state NEW -m tcp -p tcp --dport 3306 -j ACCEPT
[root@TY-STATICIP ~]# service iptables restart

-A INPUT -m state --state NEW -m tcp -p tcp --dport 22 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 80 -j ACCEPT
-A INPUT -m state --state NEW -m tcp -p tcp --dport 3306 -j ACCEPT

############################
注-Mysql远程访问权限设置

第一种方法：修改表[由于创建时方法不一，不一定可以]
[root@TY-STATICIP ~]# mysql -uroot -p
    mysql> use mysql;
    mysql> select host,user from user where user='root';
    mysql> update user set host='%' where user='root' and host='192.168.1.1';
    mysql> flush privileges;

第二种方法：授权法
#语法格式#
grant all privileges on 库名.表名 to '用户名'@'IP地址' identified by '密码' with grant option;
#立即生效#
flush privileges;
库名:要远程访问的数据库名称,所有的数据库使用“*” 
表名:要远程访问的数据库下的表的名称,所有的表使用“*” 
用户名:要赋给远程访问权限的用户名称
IP地址:可以远程访问的电脑的IP地址,所有的地址使用“%” 
密码:要赋给远程访问权限的用户对应使用的密码。

需要注意mysql的配置文件中的bindaddress 的参数和skip-networking配置

bindaddress : 设定哪些ip地址被配置，使得mysql服务器只回应哪些ip地址的请求),最好注释掉该参数或设置成为127.0.0.1以外的值。

skip-networking : 如果设置了该参数项，将导致所有TCP/IP端口没有被监听,也就是说出了本机，其他客户端都无法用网络连接到本mysql服务器，所以应该注释掉该参数。

[root@TY-STATICIP ~]# mysql -uroot -p
    mysql> use mysql;
    mysql> GRANT ALL PRIVILEGES ON zabbix.* TO 'root'@'192.168.1.1'  IDENTIFIED BY '1234567890' WITH GRANT OPTION;
    mysql> flush privileges;


#######################
[mysql 5.7使用ssl连接](http://blog.csdn.net/tanweii163/article/details/50102769)

登入mysql服务器,查看have_ssl,如果为YES,恭喜你，服务器开始支持ssl连接了。

mysql> show variables like '%ssl%';


[root@TY-CheckStaticIP ~]# netstat -lanp | grep mysqld

    ###############################################################################################################################################
八、使用源码包安装Nginx
------

######

注-参考资料：
http://jingyan.baidu.com/article/25648fc1bf60a29191fd00d3.html
https://zhidao.baidu.com/question/1513297811341220060.html
Nginx和PHP-FPM的启动、重启、停止脚本分享

#####################################################################
注-创建一个组及一个不登陆用户
[root@TY-SMTEST119 ~]# groupadd nginx
[root@TY-SMTEST119 ~]# useradd -g nginx -s /sbin/nologin -M nginx
#####################################################################
注-解压：默认在/root下
[root@TY-STATICIP ~]# tar -zxvf /home/nginx-1.12.0.tar.gz 
#####################################################################
注-进入解压目录：
[root@TY-SMTEST119 ~]# cd nginx-1.12.0/
[root@TY-SMTEST119 nginx-1.12.0]# ls
auto     CHANGES.ru  configure  html     man     src
CHANGES  conf        contrib    LICENSE  README
注-用来检测安装平台：
[root@TY-SMTEST119 nginx-1.12.0]# ./configure
checking for OS
checking for sys/filio.h ... not found
checking for EPOLLEXCLUSIVE ... not found
checking for O_PATH ... not found
checking for /dev/poll ... not found
checking for kqueue ... not found
checking for crypt() ... not found
checking for F_READAHEAD ... not found
checking for F_NOCACHE ... not found
checking for directio() ... not found
checking for dlopen() ... not found
checking for SO_SETFIB ... not found
checking for SO_ACCEPTFILTER ... not found
checking for SO_BINDANY ... not found
checking for IP_BIND_ADDRESS_NO_PORT ... not found
checking for IP_BINDANY ... not found
checking for IP_RECVDSTADDR ... not found
checking for TCP_FASTOPEN ... not found
checking for setproctitle() ... not found
checking for POSIX semaphores ... not found
checking for struct dirent.d_namlen ... not found
checking for PCRE JIT support ... not found

Configuration summary
+ using system PCRE library
+ OpenSSL library is not used
+ using system zlib library

nginx path prefix: "/usr/local/nginx"
nginx binary file: "/usr/local/nginx/sbin/nginx"
nginx modules path: "/usr/local/nginx/modules"
nginx configuration prefix: "/usr/local/nginx/conf"
nginx configuration file: "/usr/local/nginx/conf/nginx.conf"
nginx pid file: "/usr/local/nginx/logs/nginx.pid"
nginx error log file: "/usr/local/nginx/logs/error.log"
nginx http access log file: "/usr/local/nginx/logs/access.log"
nginx http client request body temporary files: "client_body_temp"
nginx http proxy temporary files: "proxy_temp"
nginx http fastcgi temporary files: "fastcgi_temp"
nginx http uwsgi temporary files: "uwsgi_temp"
nginx http scgi temporary files: "scgi_temp"

#####################################################################
注-配置安装参数:
[root@TY-SMTEST119 nginx-1.12.0]# ./configure --with-http_ssl_module --with-http_stub_status_module --with-http_gzip_static_module --http-client-body-temp-path=/var/tmp/nginx/client/ --http-proxy-temp-path=/var/tmp/nginx/proxy/ --http-fastcgi-temp-path=/var/tmp/nginx/fcgi/ --http-uwsgi-temp-path=/var/tmp/nginx/uwsgi --http-scgi-temp-path=/var/tmp/nginx/scgi --with-pcre

注-结果：
Configuration summary
+ using system PCRE library
+ using system OpenSSL library
+ using system zlib library

nginx path prefix: "/usr/local/nginx"
nginx binary file: "/usr/local/nginx/sbin/nginx"
nginx modules path: "/usr/local/nginx/modules"
nginx configuration prefix: "/usr/local/nginx/conf"
nginx configuration file: "/usr/local/nginx/conf/nginx.conf"
nginx pid file: "/usr/local/nginx/logs/nginx.pid"
nginx error log file: "/usr/local/nginx/logs/error.log"
nginx http access log file: "/usr/local/nginx/logs/access.log"
nginx http client request body temporary files: "/var/tmp/nginx/client/"
nginx http proxy temporary files: "/var/tmp/nginx/proxy/"
nginx http fastcgi temporary files: "/var/tmp/nginx/fcgi/"
nginx http uwsgi temporary files: "/var/tmp/nginx/uwsgi"
nginx http scgi temporary files: "/var/tmp/nginx/scgi"

#####################################################################
注-编译与安装：
[root@TY-SMTEST119 nginx-1.12.0]# make && make install
[root@TY-SMTEST119 nginx-1.12.0]# make clean   #清除临时文件
#####################################################################
[root@TY-SMTEST1192 ~]# mkdir -p /var/tmp/nginx/client/
[root@TY-SMTEST1192 ~]# mkdir -p /var/tmp/nginx/proxy/
[root@TY-SMTEST1192 ~]# mkdir -p /var/tmp/nginx/fcgi/
[root@TY-SMTEST1192 ~]# mkdir -p /var/tmp/nginx/uwsgi/
[root@TY-SMTEST1192 ~]# mkdir -p /var/tmp/nginx/scgi/
#####################################################################
注-启动Nginx服务：
[root@TY-SMTEST119 ~]# /usr/local/nginx/sbin/nginx  -t
nginx: the configuration file /usr/local/nginx/conf/nginx.conf syntax is ok
nginx: configuration file /usr/local/nginx/conf/nginx.conf test is successful
[root@TY-SMTEST119 ~]# /usr/local/nginx/sbin/nginx   
或者格式：Nginx安装目录 –c Nginx配置文件
[root@TY-SMTEST119 ~]# /usr/local/nginx/sbin/nginx  -c  /usr/local/nginx/conf/nginx.conf
#####################################################################
注-测试80端口：打开IE，输入服务器IP，即可出现nginx首页信息
#####################################################################
注-创建快捷启动配置文件：
[root@TY-STATICIP ~]# touch  /etc/rc.d/init.d/nginx
[root@TY-STATICIP ~]# vi  /etc/rc.d/init.d/nginx
#!/bin/bash
# chkconfig:235 85 15
# description: Nginx is an HTTP server
. /etc/rc.d/init.d/functions
start() {
        echo "Start..."
        /usr/local/nginx/sbin/nginx &> /dev/null
        if [ $? -eq 0 ];then
					echo "Start successful!"
			else
					echo "Start failed!"
			fi
	}
	stop() {
			if killproc nginx -QUIT ;then
					echo "Stopping..."
			fi
	}
	restart() {
			stop
			sleep 1
			start
	}
	reload() {
			killproc nginx -HUP
			echo "Reloading..."
	}
	configtest() {
			/usr/local/nginx/sbin/nginx -t
	}
	case $1 in
start)
        start ;;
stop)
        stop ;;
restart)
        restart ;;
reload)
        reload ;;
configtest)
        configtest ;;
*)
        echo "Usage: nginx {start|stop|restart|reload|configtest}"
        ;;
esac
[root@TY-SMTEST119 ~]# cat -n  /etc/rc.d/init.d/nginx
[root@TY-SMTEST119 ~]# chmod a+x  /etc/rc.d/init.d/nginx
[root@TY-SMTEST119 ~]# service nginx configtest
[root@TY-SMTEST119 ~]# service nginx restart
[root@TY-STATICIP ~]# chkconfig | grep nginx
[root@TY-STATICIP ~]# chkconfig --add nginx
[root@TY-STATICIP ~]# chkconfig | grep nginx
nginx           0:off   1:off   2:on    3:on    4:off   5:on    6:off
[root@TY-STATICIP ~]# chkconfig nginx on   #添加到开机启动菜单，关闭/off

####################################################################
注-测试：添加一个虚拟主机：port-8000
[root@TY-SMTEST119 ~]# vi  /usr/local/nginx/conf/nginx.conf
http {
    server{
        listen 8000;
        server_name localhost;

        location / {
        root /var/www/html;
        index test.html test.htm;
        }
    }
}
[root@TY-STATICIP ~]# service nginx configtest
[root@TY-STATICIP ~]# service nginx restart
[root@TY-STATICIP ~]# mkdir -p /var/test119/html
[root@TY-STATICIP ~]# echo '<h1>Hi!This is 8000!</h1>' > /var/test119/html/test.html

注-测试8000端口：打开IE，输入服务器IP:8000，即可出现nginx首页信息

####################################################################
[root@TY-STATICIP ~]# rm -rf nginx-1.12.0/

###############################################################################################################################################
九、使用源码包安装PHP
------

######

注-参考资料：
[PHP 下载主页](http://php.net/downloads.php)
[PHP 源码包下载链接](http://php.net/get/php-7.2.2.tar.gz/from/a/mirror)

http://php.net/manual/zh/index.php
http://php.net/manual/zh/install.unix.nginx.php
搭建阿里云lnmp环境 (centos7+nginx+MySQL5.7.9+PHP7)
https://my.oschina.net/sallency/blog/541287
http://www.sohu.com/a/142146368_794554

####################################################################
注-解压文件：
[root@TY-SMTEST119 ~]# tar -zxvf /home/php-7.0.19.tar.gz
#####################################################################
注-进入解压目录：
[root@TY-SMTEST119 ~]# cd php-7.0.19/
注-用来检测安装平台：
[root@TY-SMTEST119 php-7.0.19]# ./configure
Generating files
configure: creating ./config.status
creating main/internal_functions.c
creating main/internal_functions_cli.c
+--------------------------------------------------------------------+
| License:                                                           |
| This software is subject to the PHP License, available in this     |
| distribution in the file LICENSE.  By continuing this installation |
| process, you are bound by the terms of this license agreement.     |
| If you do not agree with the terms of this license, you must abort |
| the installation process at this point.                            |
+--------------------------------------------------------------------+

Thank you for using PHP.

config.status: creating php7.spec
config.status: creating main/build-defs.h
config.status: creating scripts/phpize
config.status: creating scripts/man1/phpize.1
config.status: creating scripts/php-config
config.status: creating scripts/man1/php-config.1
config.status: creating sapi/cli/php.1
config.status: creating sapi/cgi/php-cgi.1
config.status: creating ext/phar/phar.1
config.status: creating ext/phar/phar.phar.1
config.status: creating main/php_config.h
config.status: executing default commands
[root@TY-STATICIP php-7.0.19]# 

#####################################################################

[root@TY-STATICIP php-7.0.19]# ./configure --prefix=/usr/local/php --with-config-file-path=/usr/local/php/etc --enable-fpm --with-fpm-user=nginx  --with-fpm-group=nginx --enable-inline-optimization --disable-debug --disable-rpath --enable-shared  --enable-soap --with-libxml-dir --with-xmlrpc --with-openssl --with-mcrypt --with-mhash --with-pcre-regex --with-sqlite3 --with-zlib --enable-bcmath --with-iconv --with-bz2 --enable-calendar --with-curl --with-cdb --enable-dom --enable-exif --enable-fileinfo --enable-filter --with-pcre-dir --enable-ftp --with-gd --with-openssl-dir --with-jpeg-dir --with-png-dir --with-zlib-dir  --with-freetype-dir --enable-gd-native-ttf --enable-gd-jis-conv --with-gettext --with-gmp --with-mhash --enable-json --enable-mbstring --enable-mbregex --enable-mbregex-backtrack --with-libmbfl --with-onig --enable-pdo --with-mysqli=mysqlnd --with-pdo-mysql=mysqlnd --with-zlib-dir --with-pdo-sqlite --with-readline --enable-session --enable-shmop --enable-simplexml --enable-sockets  --enable-sysvmsg --enable-sysvsem --enable-sysvshm --enable-wddx --with-libxml-dir --with-xsl --enable-zip --enable-mysqlnd-compression-support --with-pear --enable-opcache

注-结果：
Generating files
configure: creating ./config.status
creating main/internal_functions.c
creating main/internal_functions_cli.c
+--------------------------------------------------------------------+
| License:                                                           |
| This software is subject to the PHP License, available in this     |
| distribution in the file LICENSE.  By continuing this installation |
| process, you are bound by the terms of this license agreement.     |
| If you do not agree with the terms of this license, you must abort |
| the installation process at this point.                            |
+--------------------------------------------------------------------+

Thank you for using PHP.

config.status: creating php7.spec
config.status: creating main/build-defs.h
config.status: creating scripts/phpize
config.status: creating scripts/man1/phpize.1
config.status: creating scripts/php-config
config.status: creating scripts/man1/php-config.1
config.status: creating sapi/cli/php.1
config.status: creating sapi/fpm/php-fpm.conf
config.status: creating sapi/fpm/www.conf
config.status: creating sapi/fpm/init.d.php-fpm
config.status: creating sapi/fpm/php-fpm.service
config.status: creating sapi/fpm/php-fpm.8
config.status: creating sapi/fpm/status.html
config.status: creating sapi/cgi/php-cgi.1
config.status: creating ext/phar/phar.1
config.status: creating ext/phar/phar.phar.1
config.status: creating main/php_config.h
config.status: executing default commands
[root@TY-STATICIP php-7.0.19]# 

#####################################################################
注-编译与安装:【选项多,编译时间长 20min】
[root@TY-SMTEST119 php-7.0.19]# make 
#####################################################################
[root@TY-STATICIP php-7.0.19]# make test  #时间20min
=====================================================================
WARNED TEST SUMMARY
---------------------------------------------------------------------
Temporary leak on exception [Zend/tests/temporary_cleaning_001.phpt] (warn: XFAIL section but test passes)
Fundamental memory leak test on temporaries [Zend/tests/temporary_cleaning_003.phpt] (warn: XFAIL section but test passes)
Temporary leak with switch [Zend/tests/temporary_cleaning_004.phpt] (warn: XFAIL section but test passes)
Temporary leak with foreach [Zend/tests/temporary_cleaning_005.phpt] (warn: XFAIL section but test passes)
Exception after separation during indirect write to fcall result [Zend/tests/temporary_cleaning_006.phpt] (warn: XFAIL section but test passes)
====================================================================

#####################################################################

[root@TY-STATICIP php-7.0.19]# make install 
Build complete.
Don't forget to run 'make test'.

Installing shared extensions:     /usr/local/php/lib/php/extensions/no-debug-non-zts-20151012/
Installing PHP CLI binary:        /usr/local/php/bin/
Installing PHP CLI man page:      /usr/local/php/php/man/man1/
Installing PHP FPM binary:        /usr/local/php/sbin/
Installing PHP FPM defconfig:     /usr/local/php/etc/
Installing PHP FPM man page:      /usr/local/php/php/man/man8/
Installing PHP FPM status page:   /usr/local/php/php/php/fpm/
Installing phpdbg binary:         /usr/local/php/bin/
Installing phpdbg man page:       /usr/local/php/php/man/man1/
Installing PHP CGI binary:        /usr/local/php/bin/
Installing PHP CGI man page:      /usr/local/php/php/man/man1/
Installing build environment:     /usr/local/php/lib/php/build/
Installing header files:          /usr/local/php/include/php/
Installing helper programs:       /usr/local/php/bin/
program: phpize
program: php-config
Installing man pages:             /usr/local/php/php/man/man1/
page: phpize.1
page: php-config.1
Installing PEAR environment:      /usr/local/php/lib/php/
[PEAR] Archive_Tar    - installed: 1.4.2
[PEAR] Console_Getopt - installed: 1.4.1
[PEAR] Structures_Graph- installed: 1.1.1
[PEAR] XML_Util       - installed: 1.4.2
[PEAR] PEAR           - installed: 1.10.4
Wrote PEAR system config file at: /usr/local/php/etc/pear.conf
You may want to add: /usr/local/php/lib/php to your php.ini include_path
/root/php-7.0.19/build/shtool install -c ext/phar/phar.phar /usr/local/php/bin
ln -s -f phar.phar /usr/local/php/bin/phar
Installing PDO headers:           /usr/local/php/include/php/ext/pdo/

#####################################################################
注-查看是否缺少所需的配置文件:
[root@TY-SMTEST119 etc]# pwd
/usr/local/php/etc
[root@TY-SMTEST119 etc]# ls
pear.conf  php-fpm.conf.default  php-fpm.d
#####################################################################
注-从源码包中将配置文件复制到我们指定的配置目录并重命名:
[root@TY-SMTEST119 php-7.0.19]# pwd
/root/php-7.0.19
[root@TY-SMTEST119 php-7.0.19]# cp php.ini-production /usr/local/php/etc/php.ini
[root@TY-SMTEST119 php-7.0.19]# cp /usr/local/php/etc/php-fpm.conf.default  /usr/local/php/etc/php-fpm.conf
[root@TY-SMTEST119 php-7.0.19]# cp /usr/local/php/etc/php-fpm.d/www.conf.default /usr/local/php/etc/php-fpm.d/www.conf
[root@TY-SMTEST119 php-7.0.19]# ls /usr/local/php/etc/
pear.conf  php-fpm.conf  php-fpm.conf.default  php-fpm.d  php.ini

注-php.ini-development和php.ini-production的区别如下：
1、php.ini-development 对应于 php.ini-dist，适合开发测试，如本地测试环境。
2、php.ini-production 对应于 php.ini-recommended 拥有较高的安全性设定，适合服务器上线运营产品。
#####################################################################
注-添加php-fpm启动脚本:
[root@TY-SMTEST119 php-7.0.19]# pwd
/root/php-7.0.19
[root@TY-SMTEST119 php-7.0.19]# cp sapi/fpm/init.d.php-fpm /etc/init.d/php-fpm
[root@TY-SMTEST119 php-7.0.19]# chmod a+x /etc/init.d/php-fpm
[root@TY-STATICIP ~]# chkconfig | grep php-fpm

[root@TY-STATICIP ~]# chkconfig --add php-fpm
[root@TY-STATICIP ~]# chkconfig  php-fpm on    #添加到开机启动菜单,关/off
[root@TY-STATICIP ~]# service php-fpm status
[root@TY-STATICIP ~]# service php-fpm start

守护进程管理
http://www.jb51.net/article/58796.htm

service php-fpm start/stop/restart/reload/status
/etc/init.d/php-fpm start/stop/restart/reload
#####################################################################
注-添加 PHP 命令到环境变量，在末尾加入：
[root@TY-SMTEST119 ~]# vi /etc/profile
PATH=$PATH:/usr/local/php/bin
	export PATH
	[root@TY-SMTEST119 ~]# source /etc/profile   #使改动立即生效
	[root@TY-SMTEST119 ~]# echo $PATH     #查看环境变量
/usr/lib64/qt-3.3/bin:/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:/root/bin:/usr/local/php/bin
[root@TY-SMTEST119 ~]# php -v     #查看php版本
[root@TY-SMTEST119 php-7.0.19]# service php-fpm restart
#####################################################################
注-修改PHP的配置文件：
[root@TY-SMTEST119 ~]# vi /usr/local/php/etc/php.ini
368 max_execution_time = 300
378 max_input_time = 300
389 memory_limit = 128M
656 post_max_size = 16M
809 upload_max_filesize = 2M
924 date.timezone =Asia/Shanghai
追加最后：
echo "always_populate_raw_post_data=-1" >> /usr/local/php/etc/php.ini
#####################################################################
注-重新启动及查看
[root@TY-STATICIP ~]# service php-fpm restart
[root@TY-STATICIP ~]# ps aux | grep php-fpm
#####################################################################
注-测试PHP是否安装成功
[root@TY-STATICIP ~]# vi /usr/local/nginx/conf/nginx.conf
    86      #Test PHP7.0.19，添加一个测试块
    87      server{
    88          listen    8000;
    89          server_name   localhost;
    90          
    91      location / {
    92          root /usr/local/nginx/html;
    93          index index.php test.html test.htm;
    94          }
    95      location ~* \.php$ {
		96          fastcgi_index   index.php;
		97          fastcgi_pass    127.0.0.1:9000;
		98          include         fastcgi_params;
		99          fastcgi_param   SCRIPT_FILENAME    /usr/local/nginx/html$fastcgi_script_name;
		100          fastcgi_param   SCRIPT_NAME        $fastcgi_script_name;
    101         }
    102
    103      }

[root@TY-STATICIP ~]# service nginx configtest
[root@TY-STATICIP ~]# service nginx restart
[root@TY-STATICIP ~]# echo "<?php phpinfo(); ?>"  > /usr/local/nginx/html/index.php

打开浏览器，访问 http://192.168.1.168:8000/index.php，将会显示 phpinfo() 。
###############################################################################################################################################

十、使用RPM包安装Zabbix
------

######

【参考资料】

[Zabbix 下载主页](https://www.zabbix.com/download?zabbix=3.4&os_distribution=centos&os_version=7&db=MySQL)

[Zabbix RPM包下载链接](http://repo.zabbix.com/zabbix/3.4/)

http://www.jb51.net/article/109509.htm
http://repo.zabbix.com/non-supported/rhel/6/x86_64/
http://www.2cto.com/os/201611/562936.html
http://www.th7.cn/db/mysql/201703/231079.shtml
http://www.shaoqun.com/a/248546.aspx
RHEL 6.7下安装部署Zabbix服务端
http://www.osyunwei.com/archives/9401.html
基于LNMP实现zabbix环境搭建
http://www.th7.cn/db/mysql/201703/231079.shtml

######

Zabbix的RPM安装包【如果使用源码包安装，又要使用SNMP来监控，则需在编译时添加此项--with-net-snmp】
------
    zabbix-web-3.4.7-1.el6.noarch
    zabbix-sender-3.4.7-1.el6.x86_64
    zabbix-get-3.4.7-1.el6.x86_64
    zabbix-web-mysql-3.4.7-1.el6.noarch
    zabbix-server-mysql-3.4.7-1.el6.x86_64
    zabbix-agent-3.4.7-1.el6.x86_64

######

创建Zabbix群组及用户
------
    [root@TY-SMTEST119 ~]# groupadd zabbix
    [root@TY-SMTEST119 ~]# useradd -r -g zabbix -s /bin/false -M zabbix

######

使用RPM包安装Zabbix
------
    [root@TY-STATICIP ZABBIX3.4.7]# pwd
    /home/ZABBIX3.4.7
    [root@TY-STATICIP ZABBIX3.4.7]# rpm -ivh zabbix-agent-3.4.7-1.el6.x86_64.rpm zabbix-get-3.4.7-1.el6.x86_64.rpm zabbix-sender-3.4.7-1.el6.x86_64.rpm
    [root@TY-STATICIP ZABBIX3.4.7]#  rpm -ivh zabbix-web-mysql-3.4.7-1.el6.noarch.rpm zabbix-web-3.4.7-1.el6.noarch.rpm zabbix-server-mysql-3.4.7-1.el6.x86_64.rpm 

    注-如果报字符冲突，先注释掉my.cnf的字符设置。

    注-查看安装结果：
    [root@TY-STATICIP ~]# rpm -qa | grep zabbix
    zabbix-web-3.4.7-1.el6.noarch
    zabbix-sender-3.4.7-1.el6.x86_64
    zabbix-get-3.4.7-1.el6.x86_64
    zabbix-web-mysql-3.4.7-1.el6.noarch
    zabbix-server-mysql-3.4.7-1.el6.x86_64
    zabbix-agent-3.4.7-1.el6.x86_64

######

查看Zabbix版本
------
    [root@TY-SMTEST119 ~]# rpm -q zabbix-server-mysql

######

创建Zabbix数据库并开启远程访问权限
------
    [root@TY-SMTEST119 ~]# mysql -uroot -p
    Enter password: MyNewPass4!
    mysql> CREATE DATABASE zabbix CHARACTER SET utf8 COLLATE utf8_bin;
    mysql> show databases;
    mysql> use mysql;
    mysql> select user from mysql.user;

    注-为zabbix用户开启远程登录：
    mysql> GRANT ALL PRIVILEGES ON zabbix.* TO ‘zabbix’@’localhost’ IDENTIFIED BY 'MyNewPass4!' [WITH GRANT OPTION];
    mysql> flush privileges;
    mysql> exit或quit;

    ‘zabbix’@’%’中的%表示允许本机以及远程主机使用zabbix账号登录mysql。
    ‘zabbix’@’localhost’表示只能在Mysql服务器所在主机使用zabbix账号登录mysql。
    ‘zabbix’@’远程主机IP’中的IP表示允许特定远程主机使用zabbix账号登录mysql。

    with admin option 和 with grant option 的区别：都可以把权限或者role 再赋予other users。如A获取了查询的权限，再赋予给B，则
    - 撤消A带有admin option 的system privileges 时，但赋予B的权限将保留【即A没有查询权限了，但B还有】。
    - 撤消A带有grant option 的object privileges 时，连带赋予B的权限将撤销【即A和B都没有查询权限了】。

######

把Zabbix自带的数据库导入mysql
------
    [root@TY-STATICIP ~]# ls /usr/share/doc/zabbix-server-mysql-3.4.7/
    AUTHORS  ChangeLog  COPYING  create.sql.gz  NEWS  README
    [root@TY-STATICIP ~]# zcat /usr/share/doc/zabbix-server-mysql-3.4.7/create.sql.gz | mysql -uzabbix -p zabbix
    Enter password: `MyNewPass4!`
    或者:
    [root@TY-STATICIP ~]# zcat /usr/share/doc/zabbix-server-mysql-3.4.7/create.sql.gz | mysql -uroot -pMyNewPass4! zabbix
    [注-Zabbix为目标数据库;密码最好不要明写,会提示输入]

######

修改zabbix_server.conf配置文件
------

    [root@TY-SMTEST119 ~]# vi /etc/zabbix/zabbix_server.conf
        LogFile=/var/log/zabbix/zabbix_server.log
        LogFileSize=0
        PidFile=/var/run/zabbix/zabbix_server.pid
        DBHost=localhost
        DBName=zabbix
        DBUser=zabbix
        DBPassword=MyNewPass4!
        DBSocket=/var/lib/mysql/mysql.sock
        DBPort=3306
        ListenIP=127.0.0.1
        StartTrappers=5
        StartPingers=1
        StartDiscoverers=1
        SNMPTrapperFile=/var/log/snmptrap/snmptrap.log
        HousekeepingFrequency=1
        Timeout=4
        AlertScriptsPath=/usr/lib/zabbix/alertscripts
        ExternalScripts=/usr/lib/zabbix/externalscripts
        LogSlowQueries=3000

######

添加开机启动项
------
    [root@TY-STATICIP ~]# ls /etc/init.d/ | grep zabbix
    zabbix-agent
    zabbix-server 
    [root@TY-STATICIP ~]# chkconfig | grep zabbix*
    [root@TY-SMTEST119 ~]# chkconfig --add zabbix-agent
    [root@TY-SMTEST119 ~]# chkconfig --add zabbix-server
    [root@TY-STATICIP ~]# chkconfig zabbix-server on
    [root@TY-STATICIP ~]# chkconfig zabbix-agent on
    [root@TY-STATICIP ~]# chkconfig | grep zabbix*
    [root@TY-STATICIP ~]# chkconfig --list | grep zabbix
    [root@TY-STATICIP ~]# service zabbix-server status
    [root@TY-STATICIP ~]# service zabbix-agent status
    [root@TY-STATICIP ~]# service zabbix-server start
    [root@TY-STATICIP ~]# service zabbix-agent start
    [root@TY-STATICIP ~]# service zabbix-server/zabbix-agent start|stop |status|restart

######

Zabbix-agent代理设置
------

    #默认已添加（shift+G快速定位到文末）:
    [root@TY-STATICIP ~]# cat -n  /etc/services | grep zabbix*
    10079  zabbix-agent    10050/tcp               # Zabbix Agent
    10080  zabbix-agent    10050/udp               # Zabbix Agent
    10081  zabbix-trapper  10051/tcp               # Zabbix Trapper
    10082  zabbix-trapper  10051/udp               # Zabbix Trapper

######

把Zabbix的前端文件拷贝到Nginx项目目录下：
------

    [root@TY-SMTEST119 ~]# cp -rp /usr/share/zabbix /usr/local/nginx/html/zabbix
    [root@TY-SMTEST119 ~]# chown -R nginx.nginx /usr/local/nginx/html/zabbix
    [root@TY-SMTEST119 ~]# chown -R nginx.nginx /etc/zabbix/web/
    [root@TY-SMTEST119 ~]# service zabbix-server restart

######

Q1：Zabbix-server启动失败???
------

    [root@TY-SMTEST1192 ~]# tail -n 100 /var/log/zabbix/zabbix_server.log
        44665:20170619:155054.675 using configuration file: /etc/zabbix/zabbix_server.conf
        44665:20170619:155054.675 cannot set resource limit: [13] Permission denied
        44665:20170619:155054.675 cannot disable core dump, exiting...

## A1：关闭防火墙,重启

    [root@TY-SMTEST1192 ~]# service iptables status
    iptables: Firewall is not running.
    [root@TY-SMTEST1192 ~]# setenforce 0
    [root@TY-SMTEST1192 ~]# service zabbix-server status
    zabbix_server is stopped
    [root@TY-SMTEST1192 ~]# service zabbix-server restart
    Shutting down Zabbix server:                               [  OK  ]
    Starting Zabbix server:                                    [  OK  ]
    [root@TY-SMTEST1192 ~]# service zabbix-server status
    zabbix_server (pid  44822) is running...

######

日志查看方法
------
    [root@TY-SMTEST119 zabbix]# tail /usr/local/nginx/logs/error.log
    [root@TY-SMTEST119 zabbix]# ps -ef | grep zabbix
    [root@TY-SMTEST119 zabbix]# ps aux |grep php-fpm
    [root@TY-SMTEST119 ~]# cat /var/log/zabbix/zabbix_server.log | more
    [root@TY-SMTEST119 ~]# rm zabbix_server.log

######

Q2：Zabbix客户端日志的报错
------
    37709:20170608:112016.886 using configuration file: /etc/zabbix/zabbix_server.conf
    37709:20170608:112016.889 [Z3001] connection to database 'zabbix' failed: [2002] Can't connect to local MySQL server through socket '/tmp/mysql.sock' (2)

## A2：注释掉,或修改如下

    [root@TY-SMTEST119 ~]# find / -name mysql.sock
    /var/lib/mysql/mysql.sock
    [root@TY-SMTEST119 ~]# vi /etc/zabbix/zabbix_server.conf
    DBSocket=/var/lib/mysql/mysql.sock

    [root@TY-STATICIP ~]# service zabbix-server restart
    [root@TY-STATICIP ~]# service zabbix-agent restart

######

Q3：Zabbix Web界面黑白，获取不到样式???
------

## A3：在nginx.conf中添加以下部分

    [root@TY-SMTEST119 ~]# vi /usr/local/nginx/conf/nginx.conf
    location ~* \.php$ {

            fastcgi_pass   127.0.0.1:9000;
            fastcgi_index  index.php;
            fastcgi_param  SCRIPT_FILENAME  /usr/local/nginx/html/zabbix/$fastcgi_script_name;
				#fastcgi_param   SCRIPT_NAME    $fastcgi_script_name;
            include        fastcgi_params;
        }

        location ~* ^.+\.(ico|gif|jpg|jpeg|png|html|css|htm|bmp|js|svg)$ {
            root         /usr/local/nginx/html/zabbix;
        }

######



###############################################################################################################
十一、整合Nginx，PHP，Zabbix【同上忽略即可】
------

######

    [root@TY-SMTEST119 ~]# vi /usr/local/nginx/conf/nginx.conf
        65     location ~* \.php$ {
			66              
			67              fastcgi_pass   127.0.0.1:9000;
			68              fastcgi_index  index.php;
			69              fastcgi_param  SCRIPT_FILENAME /usr/local/nginx/html/zabbix/$fastcgi_script_name;
			70              include        fastcgi_params;
			71          }
			72
			73     location ~* ^.+\.(ico|gif|jpg|jpeg|png|html|css|htm|bmp|js|svg)$ {
        74              root         /usr/local/nginx/html/zabbix;
        75          }
    [root@TY-SMTEST119 ~]# service nginx configtest
    [root@TY-SMTEST119 ~]# service nginx restart
    [root@TY-SMTEST119 ~]# service zabbix-server restart
    [root@TY-SMTEST119 ~]# service zabbix-agent restart
    [root@TY-SMTEST119 ~]# service php-fpm restart
    [root@TY-SMTEST119 ~]# service mysqld restart


    注-使用80端口登陆zabbix：
    登录zabbix的默认账户及密码：Admin和zabbix。


    注-访问192.168.1.168开始初始化ZABBIX：
    - Check Pre-Requisites ---OK
    - Configure DB Connection ---Database Host 改成 127.0.0.1
    - Zabbix Server ---默认localhost即可，其他不变。


    注-web页面初始化后生成的配置文件路径：
    [root@TY-STATICIP ldap]# cat /etc/zabbix/web/zabbix.conf.php
    <?php
    // Zabbix GUI configuration file.
    global $DB;

    $DB['TYPE']     = 'MYSQL';
		$DB['SERVER']   = '127.0.0.1';
    $DB['PORT']     = '3306';
		$DB['DATABASE'] = 'zabbix';
    $DB['USER']     = 'zabbix';
		$DB['PASSWORD'] = 'MyNewPass4!';

    // Schema name. Used for IBM DB2 and PostgreSQL.
    $DB['SCHEMA'] = '';

    $ZBX_SERVER      = 'localhost';
		$ZBX_SERVER_PORT = '10051';
    $ZBX_SERVER_NAME = 'Zabbix3.4.7';

    $IMAGE_FORMAT_DEFAULT = IMAGE_FORMAT_PNG;

######

###############################################################################################################################################
Zabbix服务器端监控
------

    [Zabbix配置详解之服务器端](https://www.cnblogs.com/maxtgood/p/6143953.html)

    [root@OCSNG-SERVER ~]# rpm -ivh /home/zabbix-agent-3.4.7-1.el6.x86_64.rpm

    [root@OCSNG-SERVER ~]# service zabbix-agent.service restart

    [root@OCSNG-SERVER ~]# vi /etc/zabbix/zabbix_agentd.conf

        LogFile=/var/log/zabbix/zabbix_agentd.log

        LogFileSize=0    #表示日志文件会不断增大;0-1024M,即增加到指定M数会自动覆盖.

        Server=127.0.0.1

        ServerActive=127.0.0.1

        Hostname=Zabbix server    #被监控客户端的主机名称

    [root@OCSNG-SERVER ~]# systemctl restart zabbix-agent.service 

    [root@OCSNG-SERVER ~]# tail -f /var/log/zabbix/zabbix_agentd.log

------


###############################################################################################################################################
初始化Zabbix时，提示LDAP未启用？
------

######

    [root@TY-STATICIP ldap]# yum -y install openldap openldap-devel
    [root@TY-STATICIP ldap]# cp -frp /usr/lib64/libldap* /usr/lib/

    [root@TY-STATICIP ~]# cd php-7.0.19/
    [root@TY-STATICIP php-7.0.19]# cd ext/ldap/
    [root@TY-STATICIP ldap]# ls
    config.m4   CREDITS  ldap.mak              php_ldap.h
    config.w32  ldap.c   LDAP_Win32_HOWTO.txt  tests
    [root@TY-STATICIP ldap]# ll /usr/local/php/bin
    total 124924
    -rwxr-xr-x. 1 root root      837 Mar  4 01:02 pear
    -rwxr-xr-x. 1 root root      858 Mar  4 01:02 peardev
    -rwxr-xr-x. 1 root root      774 Mar  4 01:02 pecl
    lrwxrwxrwx. 1 root root        9 Mar  4 01:02 phar -> phar.phar
    -rwxr-xr-x. 1 root root    14833 Mar  4 01:02 phar.phar
    -rwxr-xr-x. 1 root root 42405185 Mar  4 01:01 php
    -rwxr-xr-x. 1 root root 42234402 Mar  4 01:01 php-cgi
    -rwxr-xr-x. 1 root root     3655 Mar  4 01:02 php-config
    -rwxr-xr-x. 1 root root 43233934 Mar  4 01:01 phpdbg
    -rwxr-xr-x. 1 root root     4559 Mar  4 01:02 phpize
    [root@TY-STATICIP ldap]# /usr/local/php/bin/phpize 
    Configuring for:
    PHP Api Version:         20151012
    Zend Module Api No:      20151012
    Zend Extension Api No:   320151012

    [root@TY-STATICIP ldap]# ./configure --with-ldap --with-php-config=/usr/local/php/bin/php-config 


    [root@TY-STATICIP ldap]# make
    [root@TY-STATICIP ldap]# make install

    [root@TY-STATICIP ldap]# find / -name php.ini 
    /usr/local/php/etc/php.ini
    /etc/php.ini
    [root@TY-STATICIP ldap]# find / -name ldap.so
    /usr/lib64/bind/ldap.so
    /usr/lib64/php/modules/ldap.so
    /usr/local/php/lib/php/extensions/no-debug-non-zts-20151012/ldap.so
    /root/php-7.0.19/ext/ldap/.libs/ldap.so
    /root/php-7.0.19/ext/ldap/modules/ldap.so

    [root@TY-STATICIP ldap]# echo 'extension=/usr/local/php/lib/php/extensions/no-debug-non-zts-20151012/ldap.so' >> /usr/local/php/etc/php.ini
    [root@TY-STATICIP ~]# cat /usr/local/php/etc/php.ini 【Shift+G定位到文末】
    extension=/usr/local/php/lib/php/extensions/no-debug-non-zts-20151012/ldap.so
    [root@TY-STATICIP ldap]# service php-fpm restart
    [root@TY-STATICIP ldap]# service nginx restart

    注-打开IE，访问PHP的info(),查找LDAP,会看见已启用

    注-访问zabbix服务器IP,会登陆zabbix初始化界面,以下必须OK
                                        Current value    Required
    PHP version                             7.0.19          5.4.0   OK
    PHP option "memory_limit"               128M            128M    OK
    PHP option "post_max_size"              16M             16M     OK
    PHP option "upload_max_filesize"        2M              2M      OK
    PHP option "max_execution_time"         300             300     OK
    PHP option "max_input_time"             300             300     OK
    PHP option "date.timezone"              Asia/Shanghai           OK
    PHP databases support                   MySQL                   OK
    PHP bcmath                              on                      OK
    PHP mbstring                            on                      OK
    PHP option "mbstring.func_overload"     off             off     OK
    PHP sockets                             on                      OK
    PHP gd                                  2.1.0           2       OK
    PHP gd PNG support                      on                      OK
    PHP gd JPEG support                     on                      OK
    PHP gd FreeType support                 on                      OK
    PHP libxml                              2.7.6           2.6.15  OK
    PHP xmlwriter                           on                      OK
    PHP xmlreader                           on                      OK
    PHP LDAP                                on                      OK
    PHP ctype                               on                      OK
    PHP session                             on                      OK
    PHP option "session.auto_start"         off             off     OK
    PHP gettext                             on                      OK
    PHP option "arg_separator.output"       &               &       OK

######

###############################################################################################################################################
监控端和被监控端都要安装并启用SNMP服务。
------

    ### 安装SNMP软件：
    [root@TY-SMTEST1192 ~]# yum list | grep snmp
    net-snmp-libs.x86_64                   1:5.5-54.el6                  @rhel-media
    libvirt-snmp.x86_64                    0.0.2-4.el6                   rhel-media 
    net-snmp.x86_64                        1:5.5-54.el6                  rhel-media 
    net-snmp-devel.i686                    1:5.5-54.el6                  rhel-media 
    net-snmp-devel.x86_64                  1:5.5-54.el6                  rhel-media 
    net-snmp-libs.i686                     1:5.5-54.el6                  rhel-media 
    net-snmp-perl.x86_64                  1:5.5-54.el6                  rhel-media 
    net-snmp-python.x86_64               1:5.5-54.el6                  rhel-media 
    net-snmp-utils.x86_64                 1:5.5-54.el6                  rhel-media 
    [root@TY-SMTEST1192 ~]# yum install net-snmp.x86_64 net-snmp-libs.x86_64 net-snmp-utils.x86_64 net-snmp-devel.x86_64
    [root@TY-SMTEST1192 ~]# yum list installed | grep snmp
    net-snmp.x86_64                    1:5.5-54.el6                      @rhel-media
    net-snmp-libs.x86_64               1:5.5-54.el6                      @rhel-media
    net-snmp-utils.x86_64              1:5.5-54.el6                      @rhel-media
    net-snmp-devel.x86_64   #配置SNMPV3时使用#

    注-配置文件：
    [root@TY-SMTEST119 ~]# vi /etc/snmp/snmpd.conf
    #找到这行
    view systemview included .1.3.6.1.2.1.25.1.1
    #新增一行:获取所有数据
    view systemview included .1
    #找到以下配置,把注释去掉
    proc mountd
    proc ntalkd 4
    proc sendmail 10 1
    disk / 10000
    load 12 14 14


    [root@TY-STATICIP ~]# service snmpd status
    [root@TY-STATICIP ~]# chkconfig | grep snmp
    [root@TY-STATICIP ~]# chkconfig snmpd on 
    [root@TY-STATICIP ~]# chkconfig snmptrapd on
    [root@TY-STATICIP ~]# chkconfig | grep snmp
    [root@TY-STATICIP ~]# service snmpd start
    [root@TY-STATICIP ~]# service snmptrapd start

    ######
    注-使用iReasoning MIB Browser这个MIB浏览软件来获取设备的OID信息：有Windows和Linux版本之分。

    ######
    注-获取Zabbix Server的基本信息：
    [root@TY-SMTEST1192 ~]# snmpwalk -v 2c -c public localhost .1.3.6.1.2.1.1.1.0

    注-使用mib来获取内存可用量：
    [root@TY-SMTEST1192 ~]# snmpwalk -v 2c -c public localhost UCD-SNMP-MIB::memTotalFree.0

    注-在ZABBIX Web界面的HOSTS记录中找服务器那条,把新增SNMP,IP为：127.0.0.1,更新即可。

    ######
    注-获取目标主机的OID信息：
    [root@TY-SMTEST1192 ~]# snmpwalk -v 2c -c public 10.76.217.171 > /home/oidinfo.txt
    注-获取目标主机的MIB信息：
    [root@TY-SMTEST1192 ~]# snmpwalk -O n -v 2c -c public 10.76.217.171  > /home/oidinfo4.txt
    注-获取目标主机当前系统运行的进程：
    [root@TY-STATICIP ~]# snmpwalk -v 2c -c public 10.76.217.171 .1.3.6.1.2.1.25.4.2.1.2


######

被监控客户机WINDOWS7配置SNMP：
------
- Win7系统
- 控制台\所有控制台項目\程式和功能\开启或关闭Windows功能
- 打钩SNMP,确定
- admin运行CMD,输入services
- 找到SNMP Service设置为自动启动。
- 在安全选项卡下,打钩“传送验证设陷”;新增团体名称“public”,权限为“只读”;在从下列主机中接收SNMP封包下新增win7的IP,localhost,zabbix服务器IP。
- 重启SNMP服务

###############################################################################################################################################
# Zabbix Server性能调优
------
- 配置文件:/etc/zabbix/zabbix_server.conf
- 可能报异常的Graphs:

    Zabbix cache usage,%free

    Zabbix data gathering process busy %

- Zabbix cache useage，%free：指标是剩余的cache容量，如果这个值变的很小，就需要调整zabbix_server.conf里的缓存参数了。
- Zabbix Server Performance：主要看等待队列，队列过多的话也需要调整参数，队列过长时可以根据队列中具体的项目适当的调大下面几个参数：

    StartPollers

    StartPollersUnreachable

    StartTrappers

    StartPingers

    StartDiscoverers

    StartDBSyncers


- Cache不够用时可以根据具体的项目适当的调大下面几个参数：

    CacheSize

    HistoryCacheSize

    ValueCacheSize

    TrendCacheSize

    HistoryTextCacheSize

    MaxHousekeeperDelete：这个参数用来调整一次housekeeping删除的数据条数，如果做了partitioning的话一般不用改。


- 具体每个参数调成多少不好确定，要根据上面的图表慢慢的调，以调到cache够用，队列不长，而且服务器资源能支持的住为准。

- 本机当前修改：

######
    #StartPollers=30
    #StartPollersUnreachable=3
    #StartTrappers=5
    #StartDiscoverers=5
    #MaxHousekeeperDelete=20000
    CacheSize=128M
    StartDBSyncers=4
    HistoryCacheSize=128M
    ValueCacheSize=128M
    TrendCacheSize=128M
    #HistoryTextCacheSize=16M

    #解决Ping进程繁忙,默认开启1个。报异常：Zabbix icmp pinger processes more than 75% busy#
    StartPingers=5
    [root@TY-STATICIP ~]# vi /etc/zabbix/zabbix_server.conf
    [root@TY-STATICIP ~]# service zabbix-server restart
    [root@TY-STATICIP ~]# ps -ef |grep zabbix | grep pinger

    #报Zabbix Server进程>300#
    Configuration/Hosts/Zabbix Server/Triggers/Too many processes on {HOST.NAME}/Parent triggers:Template OS Linux即可修改#

######
###############################################################################################################################################

PING模板及图像的创建
------
- 克隆系统自带的ping模板,重命名为CHECK STATIC IP 20180305
- Update interval:1800
- History storage period:365d
- Trend storage period:540d
- 图像创建,然后选择相应的监控项，其他默认即可。

###############################################################################################################################################

上传IP数据
------
- Zabbix上创建群组：PING和各IP所在的区域群组(A01,A02...)
- 每个IP加入2个群组：PING 及 其所在区域的群组。目的是便于分类查找。
- 创建Excel表名称为zabbix_Host_Create.xlsx
- 列名依次为(hostName,visibleName,hostIp,hostgroupName1,hostgroupName2,description,templateName1)
- 列名对应的值依次为(192.168.100.10,192.168.100.10,192.168.100.10,A01,PING,192.168.100.1@24,CHECK STATIC IP 20180305),其中2358列亦可写死在程序中。

#######

    # -*- coding: utf8 -*-

    import json
    import sys
    import time
    #import urllib
    import urllib.request
    #import urllib.parse
    import xlrd
    #from urllib import request
    #from urllib.error import HTTPError
    from urllib.error import URLError
    #from urllib.request import urlopen

    class zabbix_api:
        def __init__(self):

            self.url = "http://192.168.168.168/api_jsonrpc.php"
            self.header = {"Content-Type": "application/json-rpc",
                        }



        def user_login(self):
            data = json.dumps({
                "jsonrpc": "2.0",
                "method": "user.login",
                "params": {

                    "user": "xxx",
                    "password": "xxx"
                },
                "id": 0

            })


            #data = urllib.parse.urlencode(data).encode(encoding='utf-8')
            #self.header = urllib.parse.urlencode(self.header).encode(encoding='utf-8')
            #data = bytes(urllib.parse.urlencode(data), encoding='utf-8')
            request1 = urllib.request.Request(self.url)

            for key in self.header:
                request1.add_header(key, self.header[key])

            try:
                result = urllib.request.urlopen(request1,data=data.encode("utf-8"))
                #for k, v in result.getheaders():
                #   print('%s: %s' % (k, v))
                #print('Status:', result.status, result.reason)
                #print('Data:', result.read().decode('utf-8'))
            except URLError as e:
                print("\033[041m 认证失败，请检查URL !\033[0m",e.code)
            except KeyError as e:
                print("\033[041m 认证失败，请检查用户名密码 !\033[0m", e)
            else:
                #raise JSONDecodeError("Expecting value", s, err.value) from None
                #json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
                #在下一行之前若有输出print('Data:', result.read().decode('utf-8'))，则报空值
                response1 = json.loads(result.read())
                result.close()
                self.authID = response1["result"]
                #print(response2['result'])
                return self.authID



        def host_get(self, hostName):
            data = json.dumps({
                "jsonrpc": "2.0",
                "method": "host.get",
                "params": {
                    "output": ["hostid", "name"],
                    "filter": {"host": hostName}
                },
                "auth": self.user_login(),
                "id": 1,
            })

            request2 = urllib.request.Request(self.url)
            for key in self.header:
                request2.add_header(key, self.header[key])
            try:
                result = urllib.request.urlopen(request2,data=data.encode("utf-8"))
                #for k, v in result.getheaders():
                #    print('%s: %s' % (k, v))
                #print('Status:', result.status, result.reason)
                #print('Data:', result.read().decode('utf-8'))
            except urllib.error.URLError as e:
                if hasattr(e, 'reason'):
                    print("We failed to reach a server.")
                    print('Reason: ', e.reason)
                elif hasattr(e, 'code'):
                    print("The server could not fulfill the request.")
                    print("Error code: ", e.code)
            else:
                response = json.loads(result.read())
                result.close()
                lens = len(response['result'])
                if lens > 0:
                    #return response['result'][0]['name']
                    #return response['result'][0]['hostid']
                    return hostName
                else:
                    return ""


        def hostgroup_get(self, hostgroupName=''):
            data = json.dumps({
                "jsonrpc": "2.0",
                "method": "hostgroup.get",
                "params": {
                    "output": "extend",
                    "filter": {
                        "name": hostgroupName
                    }
                },
                "auth": self.user_login(),
                "id": 1,
            })


            request3 = urllib.request.Request(self.url)
            for key in self.header:
                request3.add_header(key, self.header[key])
            try:
                result = urllib.request.urlopen(request3,data=data.encode("utf-8"))
            except urllib.error.URLError as e:
                print("Error as ", e)
            else:
                response = json.loads(result.read())
                result.close()
                if not len(response['result']):
                    print("\033[041m %s \033[0m is not exist" % hostgroupName)
                    return False
                lens = len(response['result'])

            if lens > 0:
                self.hostgroupID = response['result'][0]['groupid']
                return response['result'][0]['groupid']
            else:
                print("no GroupGet result")
                return ""



        def template_get(self, templateName=''):
            data = json.dumps({
                "jsonrpc": "2.0",
                "method": "template.get",
                "params": {
                    "output": "extend",
                    "filter": {
                        "name": templateName
                    }
                },
                "auth": self.user_login(),
                "id": 1,
            })

            request4 = urllib.request.Request(self.url)
            for key in self.header:
                request4.add_header(key, self.header[key])
            try:
                result = urllib.request.urlopen(request4,data=data.encode("utf-8"))
            except urllib.error.URLError as e:
                print("Error as ", e)
            else:
                response = json.loads(result.read())
                result.close()
                self.templateID = response['result'][0]['templateid']
                return response['result'][0]['templateid']




        def host_create(self, hostName, visibleName, hostIp, hostgroupName1, hostgroupName2, templateName1, description):
            data = json.dumps({
                "jsonrpc": "2.0",
                "method": "host.create",
                "params": {
                    "host": hostName,
                    "name": visibleName,
                    "description": description,
                    "interfaces": [
                        {
                            "type": 1,
                            "main": 1,
                            "useip": 1,
                            "ip": hostIp,
                            "dns": "",
                            "port": "10050"
                        }
                    ],
                    "groups": [
                        {
                            "groupid": self.hostgroup_get(hostgroupName1)
                        },
                        {
                            "groupid": self.hostgroup_get(hostgroupName2)
                        }
                    ],
                    "templates": [
                        {
                            "templateid": self.template_get(templateName1)
                        }
                    ],
                },
                "auth": self.user_login(),
                "id": 1
            })


            request5 = urllib.request.Request(self.url)
            for key in self.header:
                request5.add_header(key, self.header[key])
            try:
                result = urllib.request.urlopen(request5,data=data.encode("utf-8"))
            except urllib.error.URLError as e:
                print("Error as ", e)
            else:
                response = json.loads(result.read())
                result.close()
                #print("HOST:%s is Created! Group:%s %s TemplateName:%s" %(hostIp, hostgroupName1, hostgroupName2, templateName1))
                print("HOST:%s is Created!" %(hostIp))
                print("Group:%s %s" %(hostgroupName1, hostgroupName2))
                print("TemplateName:%s" %(templateName1))
                self.hostid = response['result']['hostids']
                return response['result']['hostids']


    if __name__ == "__main__":
        #print(sys.getdefaultencoding())
        zabbix = zabbix_api()
        workbook = xlrd.open_workbook('E:\zabbix_Host_Create.xlsx')


        table = workbook.sheets()[0]
        nrows = table.nrows
        #print(nrows)
        for row in range(nrows-1):
            hostname = table.cell(row+1, 0).value
            visible = table.cell(row+1, 1).value
            hostip = table.cell(row+1, 2).value
            hostgroup1 = table.cell(row+1, 3).value
            hostgroup2 = table.cell(row+1, 4).value
            desc = table.cell(row+1, 5).value
            hosttemp = table.cell(row+1, 6).value
            #hosttemp1 = table.cell(row+1, 6).value
            visible = hostgroup1+"@"+visible
            print(time.strftime('%Y-%m-%d %H:%M:%S',time.localtime(time.time())))
            print(row+1)  #输出行数
            hostnameGet = zabbix.host_get(hostname)
            #print(hostnameGet)
            if hostnameGet == "":
                #zabbix.host_create(hostname, visible, hostip, hostgroup, hosttemp, hosttemp1)
                zabbix.host_create(hostname, visible, hostip, hostgroup1, hostgroup2, hosttemp, desc)
                print("Creat hosts record Successed!!!")
                print("--------------------------------------------------------------")
            else:
                print("%s have exist! Cannot recreate !\n" % hostnameGet)
定制Zabbix Web GUI
    [root@LocalHost ~]# diff /usr/local/nginx/html/zabbix/hostinventories.php  /usr/local/nginx/html/zabbix/hostinventories.php.bak
    44c44
    <                                                               IN('"name","pr_macaddress_a","pr_name","pr_os","pr_type_full","pr_tag","pr_type","pr_clock"'),
    ---
    >                                                               IN('"name","pr_macaddress_a","pr_name","pr_os","pr_serialno_a","pr_tag","pr_type"'),
    178c178
    <                       'type_full',
    ---
    >                       'serialno_a',
    212,230d211
    <                         foreach ($data['hosts'] as $num => $host) {
		<                               $itemids = API::Item()->get([
		<                               'output' => ['itemid'],
		<                               'hostids' => array($host['hostid']),
		<                               'filter' => ['key_' => 'icmpping'],
		<                               'preservekeys' => true
		<                               ]);
		<                               $itemid = array_keys($itemids);
		<                               $sql = 'select clock from history_uint where itemid='.$itemid[0].' and value=1 order by clock desc limit 1;';
		<                               $res = DBselect($sql);
		<                               $clk = DBfetch($res);
		<                               if($clk){
		<                                       $data['hosts'][$num]['inventory']['clock']=floor((time() - $clk['clock'])/86400);
		<                               }
		<                               else{
		<                                       $data['hosts'][$num]['inventory']['clock']='999';
    <                               }
    <                       }
    < 
    248c229
    <                               'pr_type_full' => 'type_full',
    ---
    >                               'pr_serialno_a' => 'serialno_a',
    250,251c231
    <                               'pr_macaddress_a' => 'macaddress_a',
    <                               'pr_clock' => 'clock'
    ---
    >                               'pr_macaddress_a' => 'macaddress_a'
    [root@LocalHost ~]# 

    ####################################################################################################################################################

    [root@LocalHost ~]# diff /usr/local/nginx/html/zabbix/include/views/inventory.host.list.php /usr/local/nginx/html/zabbix/include/views/inventory.host.list.php.bak
    42d41
    < $hyf=array('Status','Type','UName','UID','DEP','TEL','ReqTicket','Detail','ITName','AssignDate');
		44,48c43
		<       for($i=0;$i<10;$i++){
    <               if($inventoryField['title'] == $hyf[$i]){
		<                       $inventoryFieldsComboBox->addItem($inventoryField['db_field'], $inventoryField['title']);
		<               }
		<       }
		---
		>       $inventoryFieldsComboBox->addItem($inventoryField['db_field'], $inventoryField['title']);
    72,77c67,72
    <               make_sorting_header('UName', 'pr_name', $this->data['sort'], $this->data['sortorder']),
    <               make_sorting_header('Status', 'pr_type', $this->data['sort'], $this->data['sortorder']),
    <               make_sorting_header('DEP', 'pr_os', $this->data['sort'], $this->data['sortorder']),
    <               make_sorting_header('Type', 'pr_type_full', $this->data['sort'], $this->data['sortorder']),
    <               make_sorting_header('AssignDate', 'pr_tag', $this->data['sort'], $this->data['sortorder']),
    <               make_sorting_header('OfflineDays', 'pr_clock', $this->data['sort'], $this->data['sortorder'])
    ---
    >               make_sorting_header(_('Name'), 'pr_name', $this->data['sort'], $this->data['sortorder']),
    >               make_sorting_header(_('Type'), 'pr_type', $this->data['sort'], $this->data['sortorder']),
    >               make_sorting_header(_('OS'), 'pr_os', $this->data['sort'], $this->data['sortorder']),
    >               make_sorting_header(_('Serial number A'), 'pr_serialno_a', $this->data['sort'], $this->data['sortorder']),
    >               make_sorting_header(_('Tag'), 'pr_tag', $this->data['sort'], $this->data['sortorder']),
    >               make_sorting_header(_('MAC address A'), 'pr_macaddress_a', $this->data['sort'], $this->data['sortorder'])
    95c90
    <               zbx_str2links($host['inventory']['type_full']),
		---
		>               zbx_str2links($host['inventory']['serialno_a']),
    97c92
    <               zbx_str2links($host['inventory']['clock'])
		---
		>               zbx_str2links($host['inventory']['macaddress_a'])
    [root@LocalHost ~]# 

    #####################################################################################################################################################

    [root@LocalHost ~]# diff /usr/local/nginx/html/zabbix/include/views/configuration.host.edit.php /usr/local/nginx/html/zabbix/include/views/configuration.host.edit.php.bak
    718,719d717
    < $fieldarr = array("type", "type_full", "name", "alias", "os", "os_full", "os_short", "serialno_a", "serialno_b", "tag");
		< 
		723,724d720
		<         if (in_array($field_name, $fieldarr)){
    < 
    769d764
    <         }
    [root@LocalHost ~]# 



    #####################################################################################################################################################

    [root@LocalHost ~]# diff /usr/local/nginx/html/zabbix/include/hosts.inc.php /usr/local/nginx/html/zabbix/include/hosts.inc.php.bak
    99c99
    <                       'title' => 'Status'
    ---
    >                       'title' => _('Type')
    104c104
    <                       'title' => 'Type'
    ---
    >                       'title' => _('Type (Full details)')
    109c109
    <                       'title' => 'UName'
    ---
    >                       'title' => _('Name')
    114c114
    <                       'title' => 'UID'
    ---
    >                       'title' => _('Alias')
    119c119
    <                       'title' => 'DEP'
    ---
    >                       'title' => _('OS')
    124c124
    <                       'title' => 'TEL'
    ---
    >                       'title' => _('OS (Full details)')
    129c129
    <                       'title' => 'ReqTicket'
    ---
    >                       'title' => _('OS (Short)')
    134c134
    <                       'title' => 'Detail'
    ---
    >                       'title' => _('Serial number A')
    139c139
    <                       'title' => 'ITName'
    ---
    >                       'title' => _('Serial number B')
    144c144
    <                       'title' => 'AssignDate'
    ---
    >                       'title' => _('Tag')
    [root@LocalHost ~]# 



    #####################################################################################################################################################

    [root@LocalHost ~]# diff /usr/local/nginx/html/zabbix/hostinventoriesoverview.php /usr/local/nginx/html/zabbix/hostinventoriesoverview.php.hyf322.bak
    77d76
    < $hyf=['Status','Type','UName','UID','DEP','TEL','ReqTicket','Detail','ITName','AssignDate'];
		79,80d77
		<         for($i=0;$i<10;$i++){
    <                 if($inventoryField['title'] == $hyf[$i]){
    89d85
    < }}
    90a87
    > 
    [root@LocalHost ~]# 




    #####################################################################################################################################################

    [root@LocalHost ~]# diff /usr/local/nginx/html/zabbix/include/views/inventory.host.list.php /usr/local/nginx/html/zabbix/include/views/inventory.host.list.php.hyf322.bak
    42d41
    < $hyf=array('Status','Type','UName','UID','DEP','TEL','ReqTicket','Detail','ITName','AssignDate');
		44,48c43
		<       for($i=0;$i<10;$i++){
    <               if($inventoryField['title'] == $hyf[$i]){
		<                       $inventoryFieldsComboBox->addItem($inventoryField['db_field'], $inventoryField['title']);
		<               }
		<       }
		---
		>       $inventoryFieldsComboBox->addItem($inventoryField['db_field'], $inventoryField['title']);
    75c70
    <               make_sorting_header('Type', 'pr_type_full', $this->data['sort'], $this->data['sortorder']),
    ---
    >               make_sorting_header('Detail', 'pr_serialno_a', $this->data['sort'], $this->data['sortorder']),
    95c90
    <               zbx_str2links($host['inventory']['type_full']),
		---
		>               zbx_str2links($host['inventory']['serialno_a']),
    [root@LocalHost ~]# 
    #####################################################################################################################################################

###############################################################################################################################################

更新IP数据
------
    # -*- coding: utf8 -*-

import json
import sys
import time
#import urllib
import urllib.request
#import urllib.parse
import xlrd
#from urllib import request
#from urllib.error import HTTPError
from urllib.error import URLError
#from urllib.request import urlopen

class zabbix_api:
    def __init__(self):

        self.url = "http://10.76.16.188/api_jsonrpc.php"
        self.header = {"Content-Type": "application/json-rpc",
                    }



    def user_login(self):
        data = json.dumps({
            "jsonrpc": "2.0",
            "method": "user.login",
            "params": {

                "user": "Admin",
                "password": "zabbix"
            },
            "id": 0   
        })


        #data = urllib.parse.urlencode(data).encode(encoding='utf-8')
        #self.header = urllib.parse.urlencode(self.header).encode(encoding='utf-8')
        #data = bytes(urllib.parse.urlencode(data), encoding='utf-8')
        request1 = urllib.request.Request(self.url)

        for key in self.header:
            request1.add_header(key, self.header[key])

        try:
            result = urllib.request.urlopen(request1,data=data.encode("utf-8"))
            #for k, v in result.getheaders():
            #   print('%s: %s' % (k, v))
            #print('Status:', result.status, result.reason)
            #print('Data:', result.read().decode('utf-8'))
        except URLError as e:
            print("\033[041m 认证失败，请检查URL !\033[0m",e.code)
        except KeyError as e:
            print("\033[041m 认证失败，请检查用户名密码 !\033[0m", e)
        else:
            #raise JSONDecodeError("Expecting value", s, err.value) from None
            #json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)
            #在下一行之前若果有输出print('Data:', result.read().decode('utf-8'))，则报空值
            response1 = json.loads(result.read())
            result.close()
            self.authID = response1["result"]
            #print(response2['result'])
            return self.authID

    def hostID_get(self, hostName):
        data = json.dumps({
            "jsonrpc": "2.0",
            "method": "host.get",
            "params": {
                "output": ["hostid", "name"],
                "filter": {"host": hostName}
            },
            "auth": self.user_login(),
            "id": 1,
        })

        request2 = urllib.request.Request(self.url)
        for key in self.header:
            request2.add_header(key, self.header[key])
        try:
            result = urllib.request.urlopen(request2,data=data.encode("utf-8"))
            #for k, v in result.getheaders():
            #    print('%s: %s' % (k, v))
            #print('Status:', result.status, result.reason)
            #print('Data:', result.read().decode('utf-8'))
        except urllib.error.URLError as e:
            if hasattr(e, 'reason'):
                print("We failed to reach a server.")
                print('Reason: ', e.reason)
            elif hasattr(e, 'code'):
                print("The server could not fulfill the request.")
                print("Error code: ", e.code)
        else:
            response = json.loads(result.read())
            result.close()
            lens = len(response['result'])
            if lens > 0:
                return response['result'][0]['hostid']
            else:
                return ""


    # -1 - (default)disabled; 0 - manual; 1 - automatic.
    def Inventory_Update(self, hostID, ipstatus, usetype, username, userid, department, telephone,reqTicket,detail,ITName,assignDate):
        data = json.dumps({
            "jsonrpc": "2.0",
            "method": "host.update",
            "params": {
            "hostid": hostID,
            "inventory_mode": 0,
            "inventory": {
                "type": ipstatus,
                "type_full": usetype,
                "name": username,
                "alias": userid,
                "os": department,
                "os_full": telephone,
                "os_short": reqTicket,
                "serialno_a": detail,
                "serialno_b": ITName,
                "tag": assignDate,
                }
            },

            "auth": self.user_login(),
            "id": 1
        })



        request5 = urllib.request.Request(self.url)
        for key in self.header:
            request5.add_header(key, self.header[key])
        try:
            result = urllib.request.urlopen(request5,data=data.encode("utf-8"))
        except urllib.error.URLError as e:
            print("Error as ", e)
        else:
            response = json.loads(result.read())
            result.close()

            self.hostid = response['result']['hostids']
            return response['result']['hostids']


if __name__ == "__main__":
    #print(sys.getdefaultencoding())
    zabbix = zabbix_api()
    workbook = xlrd.open_workbook('E:\zabbix_Host_Lists2.xlsx')


    table = workbook.sheets()[0]
    nrows = table.nrows
    #print(nrows)
    for row in range(nrows-1):
        hostname = table.cell(row+1, 0).value
        ipstatus = table.cell(row+1, 1).value
        usetype = table.cell(row+1, 2).value
        username = table.cell(row+1, 3).value
        userid = table.cell(row+1, 4).value
        department = table.cell(row+1, 5).value
        telephone = table.cell(row+1, 6).value
        reqTicket = table.cell(row+1, 7).value
        detail = table.cell(row+1, 8).value
        ITName = table.cell(row+1, 9).value
        assignDate = table.cell(row+1, 10).value


        #print(time.strftime('%Y-%m-%d %H:%M:%S',time.localtime(time.time())))

        print(row+1)  #输出行数
        time.sleep(2)
        hostIDGet = zabbix.hostID_get(hostname)
        print(hostIDGet)

        if hostIDGet != "":
            zabbix.Inventory_Update(hostIDGet, ipstatus, usetype, username, userid, department, telephone,reqTicket,detail,ITName,assignDate)
            print("%s Inventory_Update Successed!!!" % hostname)
            print("--------------------------------------------------------------")
        else:
            print("%s not exist! \n" % hostname)
#################




###############################################################################################################################################
配置Mysql数据备份
------
- [使用 xtrabackup 进行MySQL数据库物理备份](https://www.2cto.com/database/201511/449436.html)
- [Percona XtraBackup 2.4 innobackupex全量、增量备份恢复流程](http://blog.itpub.net/26506993/viewspace-2088737/)
- [percona之innobackup备份数据库](https://blog.csdn.net/crj_9527/article/details/51094315)
- [MySQL备份innodbackupex使用](https://blog.csdn.net/jerry____wang/article/details/51591857)
- [mysql innobackup 备份脚本]( https://www.cnblogs.com/wangshaojie/p/7132738.html)
- 生产环境中为了数据一致性最好是ROW模式，因为其他的模式数据会丢失。

######

    [root@ocsng-server ~]# yum -y install perl perl-devel libaio libaio-devel perl-Time-HiRes perl-DBD-MySQL

    [root@ocsng-server ~]# ls /home/*.rpm
        /home/libev-4.15-1.el6.rf.x86_64.rpm      
        /home/percona-xtrabackup-24-2.4.9-1.el6.x86_64.rpm          
        /home/percona-xtrabackup-24-debuginfo-2.4.9-1.el6.x86_64.rpm  
        /home/percona-xtrabackup-test-24-2.4.9-1.el6.x86_64.rpm

    [root@ocsng-server ~]# rpm -ivh /home/*.rpm
    Preparing...                          ################################# [100%]
    Updating / installing...
    1:libev-4.15-1.el6.rf              ################################# [ 25%]
    2:percona-xtrabackup-24-2.4.9-1.el6################################# [ 50%]
    3:percona-xtrabackup-test-24-2.4.9-################################# [ 75%]
    4:percona-xtrabackup-24-debuginfo-2################################# [100%]

    [root@ocsng-server ~]# innobackupex -v
    innobackupex version 2.4.9 Linux (x86_64) (revision id: a467167cdd4)

    [root@ocsng-server ~]# rpm -ql percona-xtrabackup-24
    /usr/bin/innobackupex
    /usr/bin/xbcloud
    /usr/bin/xbcloud_osenv
    /usr/bin/xbcrypt
    /usr/bin/xbstream
    /usr/bin/xtrabackup
    /usr/share/doc/percona-xtrabackup-24-2.4.9
    /usr/share/doc/percona-xtrabackup-24-2.4.9/COPYING
    /usr/share/man/man1/innobackupex.1.gz
    /usr/share/man/man1/xbcrypt.1.gz
    /usr/share/man/man1/xbstream.1.gz
    /usr/share/man/man1/xtrabackup.1.gz
    #说明：Xtrabackup有两个主要的工具：xtrabackup、innobackupex
    #a、xtrabackup只能备份InnoDB和XtraDB两种数据表，而不能备份MyISAM数据表
    #b、innobackupex是一个perl脚本封装了xtrabackup。支持同时备份InnoDB和MyISAM引擎的表。

######

创建备份用户并赋予相应权限
------
- 最基本的权限：这些权限仅仅只能完成：全备，增量备份，恢复；

    create user 'dbbackup'@'localhost' identified by 'dpbackup#20180326';

    grant reload,lock tables,replication client on *.* to 'dbbackup'@'localhost';

- 如需要部分备份，export表，import表，还需要：

    grant create tablespace on *.* to 'dbbackup'@'localhost';

- 如还需要在备份的过程中对锁进行一些优化，防止发生阻塞所有DML的情况，则还需要：

    grant process,super on *.* to 'dbbackup'@'localhost';

- 显示已分配的权限：

    show grants for 'dbbackup'@'localhost'\G;

- 本机配置如下：

######

    [root@TY-STATICIP ~]# mysql -uroot -p
    MyNewPass4!

    mysql> create user 'dbbackup'@'localhost' identified by 'dpbackup#20180326';
    Query OK, 0 rows affected (0.00 sec)

    mysql> grant select,show databases,reload,lock tables,replication client on *.* to 'dbbackup'@'localhost';
    Query OK, 0 rows affected (0.00 sec)

    mysql> grant create tablespace on *.* to 'dbbackup'@'localhost';
    Query OK, 0 rows affected (0.00 sec)

    mysql> grant process,super on *.* to 'dbbackup'@'localhost';
    Query OK, 0 rows affected (0.00 sec)

    mysql> show grants for 'dbbackup'@'localhost'\G
    *************************** 1. row ***************************
    Grants for dbbackup@localhost: GRANT RELOAD, PROCESS, SUPER, LOCK TABLES, REPLICATION CLIENT, CREATE TABLESPACE ON *.* TO 'dbbackup'@'localhost' 
    1 row in set (0.00 sec)

    mysql> flush privileges;
    Query OK, 0 rows affected (0.00 sec)

    mysql> show databases;


######

Mysql Backup Data存放路径
------
- 备份路径:/home/mysqlbackup
- 压缩档存放路径:/home/mysqlbackup/backup
- 脚本存放路径：/home/mysqlbackup.sh
- 脚本内容如下：1-6增备,7全备。

###### 

    #Full Backup once a week;Other day Incremental Backup.#
    #!/bin/bash 

    #2018-03-23_11:24:16#
    format_time=`date +"%Y-%m-%d_%H:%M:%S"` 

    #1,2,3,4,5,6,7#
    week=`date +%u` 

    #/usr/bin/innobackupex#
    backupbin=/usr/bin/

    #backupdir#
    backdir=/home/mysqlbackup
    tardir=/home/mysqlbackup/backup
    file_cnf=/etc/my.cnf

    #backup user info#
    user_name=dbbackup
    password=dpbackup#20180326

    #The target database that needs to be backed up#
    db="zabbix mysql"
    out_log=$backdir/xtrabackup_log
		time_cost=$backdir/timecost.txt
    tar_cost=$backdir/tarcost.txt
    bakdate=`date +"%m-%d"`

    ###########################################
    #yesterday=`date -d "yesterday" +"%m-%d"` #
    #ENDTIME=`date +"%Y-%m-%d %H:%M:%S"`      #
    #begin_date=`date -d  "$BEGINTIME" +%s`   #
    #end_date=`date -d  "$ENDTIME" +%s`       #
    #spendtime=`expr $end_date - $begin_date` #
    ###########################################

    if [ ! -d "$backdir" ];then
				mkdir -p $backdir
    fi


    if [ ! -d "$tardir" ];then
				mkdir -p $tardir
    fi



    if [ -d "$backdir/full" ] && [ $week -eq 7 ];then
            tar -zcvf    $tardir/backup_$bakdate.tar.gz $backdir/* --exclude backup
				rm -rf $backdir/full $backdir/inc* $backdir/*.txt
    fi


    num_file=`ls -1 $tardir|wc -l`
    if [ $num_file -gt 4 ]; then
    rm -r `ls -rt $tardir/*|head -n1`
    fi


    #Full backup 

    if [ ! -d "$backdir/full" ];then
				BEGINTIME=`date +"%Y-%m-%d %H:%M:%S"`
				echo "##### Full backup at $BEGINTIME start" >> $time_cost
				innobackupex --defaults-file=$file_cnf --no-timestamp --user=$user_name --password=$password --socket=/var/lib/mysql/mysql.sock  $backdir/full 1> $out_log.full_$format_time.txt  2>&1
				ENDTIME=`date +"%Y-%m-%d %H:%M:%S"`
				echo " It takes full backup at $ENDTIME END" >> $time_cost
				begin_date=`date -d  "$BEGINTIME" +%s`
				end_date=`date -d  "$ENDTIME" +%s`
				spendtime=`expr $end_date - $begin_date`
				echo " Run time full backup $spendtime sec " >> $time_cost
            `cat $time_cost |mail -s 'mysql backup time' S7653119@test119.com`
            exit 0
    fi

    # The No.$week incremental backup!!!
		if [ ! -d "$backdir/inc$week" ] && [ $week -ne 7 ];then 
            BEGINTIME=`date +"%Y-%m-%d %H:%M:%S"`
            echo "##### The No.$week incremental backup at $BEGINTIME Start!" >> $time_cost
				innobackupex --defaults-file=$file_cnf  --no-timestamp --user=$user_name --password=$password --socket=/var/lib/mysql/mysql.sock  --incremental  $backdir\/inc$week  --incremental-basedir=$backdir/full 1> $out_log.inc$week.$format_time.txt 2>&1
            ENDTIME=`date +"%Y-%m-%d %H:%M:%S"`
            echo "It takes inc$week backup at $ENDTIME END!" >> $time_cost
				begin_date=`date -d  "$BEGINTIME" +%s`
				end_date=`date -d  "$ENDTIME" +%s`
				spendtime=`expr $end_date - $begin_date`
				echo "Run time  No.$week $spendtime sec! " >> $time_cost
            `cat $time_cost |mail -s 'mysql backup time' S7653119@test119.com`
    exit 0
    fi


######
定时每天20:01执行
------
    [root@TY-STATICIP ~]# echo "1 20 * * * root /home/mysqlbackup.sh > /dev/null 2>&1" >> /etc/crontab
    #查看执行结果#
    [root@TY-STATICIP ~]# tail -f /var/log/cron

###############################################################################################################################################
增加IP Phone分配图
------
- 把首页的帮助/？链接替换成IP Phone分配图的链接

######

    [root@TY-SMTEST1192 ~]# find /usr/local/nginx/html/zabbix/* | xargs grep -ri "www.zabbix.com/documen" -l |grep .php
    /usr/local/nginx/html/zabbix/app/views/layout.htmlpage.menu.php

    修改为：(new CLink(SPACE, 'http://192.168.1.168/index.html'))


    #图片位置与index.html同目录，否则自行修改引用路径#
    [root@TY-SMTEST1192 ~]# vi /usr/local/nginx/html/zabbix/index.html 
    <!DOCTYPE html>
    <html>
    <head>
    <title>IP Phone Assign Picture</title>
    <style type="text/css">
    p {
        top: 100px;
        width: 1000px;
        height: 1500px;
        border: solid 1px #666;
        margin: 0 auto;
        overflow: hidden;
    }
    p img {
        transition: all 0.5s;
        cursor: pointer;
    }
    </style>
    </head>
    <body>
    <P><img src="SIP_IP_PHONE.JPG" width="1000" height="1500" alt="/usr/local/nginx/html/zabbix/SIP_IP_PHONE.JPG [layout.htmlpage.menu.php]"/></p>
    </body>
    </html>


    [root@TY-SMTEST1192 ~]# service zabbix-server restart


##########################################