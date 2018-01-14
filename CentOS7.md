------
## 时间同步配置 ##

### 参考资料 ###

[Linux定时任务Crontab命令详解](https://www.cnblogs.com/intval/p/5763929.html)

### 1）网络时间服务器 ###

NTP服务器(上海) ：ping ntp.api.bz

中国ntp服务器：ping cn.pool.ntp.org

time.nist.gov

asia.pool.ntp.org

### 2）时间同步工具 ###

rdate:rdate -s

ntpdate:ntpdate -u(使用-u参数会返回误差，也可以使用-s)

### 3）安装ntp工具 ###

[root@Ansible168 ~]# yum -y install ntp

### 4）查看硬件和系统时间 ###

[root@Ansible168 ~]# hwclock -r

[root@Ansible168 ~]# date -R

### 5）同步时间配置 ###

1.修改时区配置文件

[root@Ansible168 ~]# vi /etc/sysconfig/clock

    ZONE="Asia/Shanghai"

    UTC=false

    ARC=false

2.删除默认配置

    rm -rf /etc/localtime

3.重新指定配置

    ln -s /usr/share/zoneinfo/Asia/Shanghai /etc/localtime

4.同步系统时间

    /usr/sbin/ntpdate -u cn.pool.ntp.org

5.同步硬件时间

    hwclock --systohc

6.强制系统时间写入CMOS

    hwclock -w

### 6）自动同步时间 ###

1.配置开机启动校验

[root@Ansible168 ~]# vi /etc/rc.d/rc.local

    /usr/sbin/ntpdate -u cn.pool.ntp.org> /dev/null 2>&1; /sbin/hwclock -w

2.配置定时任务

正斜线（/）：可以用正斜线指定时间的间隔频率，例如“0-23/2”表示每两小时执行一次。同时正斜线可以和星号一起使用，例如*/10，如果用在minute字段，表示每十分钟执行一次。

[root@Ansible168 ~]# vi /etc/crontab

    */10 * * * * root /usr/sbin/ntpdate -u cn.pool.ntp.org > /dev/null 2>&1; /sbin/hwclock -w 

或者

[root@Ansible168 ~]# crontab -e

    00 10 * * * /usr/sbin/ntpdate -u cn.pool.ntp.org > /dev/null 2>&1; /sbin/hwclock -w

或者

[root@Ansible168 ~]# crontab -e

    30 5 * * * /usr/sbin/ntpdate -u cn.pool.ntp.org && /sbin/clock --systohc

### 7）查看crontab定时任务是否执行 ###

[root@Ansible168 ~]# tail -f /var/log/cron

[root@Ansible168 ~]# tail -f /var/spool/mail/root

或者将crontab任务执行结果累加输出到日志文件中。

------

## 配置163的镜像源 ##

### 1）下载repo文件 ###

wget http://mirrors.163.com/.help/CentOS7-Base-163.repo
 
### 2）备份并替换系统的repo文件 ###

cp CentOS7-Base-163.repo /etc/yum.repos.d/ 

cd /etc/yum.repos.d/ 

mv CentOS-Base.repo CentOS-Base.repo.bak 

mv CentOS7-Base-163.repo CentOS-Base.repo
 
### 3）执行yum源更新命令 ###

yum clean all 

yum makecache 

yum update -y

### 4）注意事项 ###

有时镜像路径不存在，需要适当修改。

------

## ifconfig不可用 ##

**1）下载安装**   

rpm -ivh net-tools-2.0-0.17.20131004git.el7.x86_64.rpm

------