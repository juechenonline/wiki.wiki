------
## 时间同步配置 ##


------

## 配置163的镜像源 ##

**1）下载repo文件**

wget http://mirrors.163.com/.help/CentOS7-Base-163.repo
 
**2）备份并替换系统的repo文件** 

cp CentOS7-Base-163.repo /etc/yum.repos.d/ 

cd /etc/yum.repos.d/ 

mv CentOS-Base.repo CentOS-Base.repo.bak 

mv CentOS7-Base-163.repo CentOS-Base.repo
 
**3）执行yum源更新命令** 

yum clean all 

yum makecache 

yum update -y

**4）注意事项**

有时镜像路径不存在，需要适当修改。

------

## ifconfig不可用 ##

**1）下载安装**   

rpm -ivh net-tools-2.0-0.17.20131004git.el7.x86_64.rpm

------