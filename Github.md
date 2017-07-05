搭建Git本地服务器<br/>

一、背景：<br/>
远程仓库实际上和本地仓库没啥不同，纯粹为了7x24小时开机并交换大家的修改。<br/>

GitHub就是一个免费托管开源代码的远程仓库。但是对于某些视源代码如生命的商业公司来说，既不想公开源代码，又舍不得给GitHub交保护费，那就只能自己搭建一台Git服务器作为私有仓库使用。<br/>

搭建Git服务器需要准备一台运行Linux的机器，强烈推荐用Ubuntu或Debian，这样，通过几条简单的apt命令就可以完成安装。<br/>

版本控制可以帮助我们实现两件事情：<br/>
1）自动记录每次的修改，并且可以方便的切换到任一版本<br/>
2）可以完成多人协作开发<br/>


1.Git 总结<br/>
•	分布式<br/>
•	存储快照而非差异<br/>
•	本地有完全的版本库，几乎所有操作都在本地<br/>
•	有内在的一致性，SHA1<br/>
•	优秀的分支管理<br/>
•	支持各种协同模式<br/>
•	开源，有一些第三方软件可整合使用，几乎所有操作都是<br/>
•	安全性较高<br/>
2.与CVS/SVN，Git 的优势<br/>
•	支持离线开发，离线Repository（仓库）<br/>
•	强大的分支功能，适合多个独立开发者协作<br/>
•	速度快<br/>

二、常用开源项目许可证：<br/>

 

三、环境：<br/>
服务器端：RHEL6.7_x64<br/>
客户端：WIN7_x86，Git-2.13.1.2-32-bit.exe<br/>

四、参考资料：

http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000/00137583770360579bc4b458f044ce7afed3df579123eca000

http://www.jb51.net/article/104155.htm

客户端安装：<br/>
http://jingyan.baidu.com/article/90895e0fb3495f64ed6b0b50.html<br/>

win下GIT GUI的使用教程 - 阳光正温暖 - 博客频道 - CSDN.NET<br/>

http://www.open-open.com/lib/view/open1328069733264.html<br/>

http://www.linuxidc.com/Linux/2017-05/143747.htm<br/>

五、安装步骤：<br/>
第一步，【服务器端】安装git：<br/>
[root@TY-SMTEST1192 ~]# yum install git<br/>
[root@TY-SMTEST1192 ~]# git --version<br/>
git version 1.7.1<br/>
第二步，【服务器端】创建 git 用户来管理 Git 服务，并设置密码：<br/>
[root@TY-SMTEST1192 ~]# useradd git<br/>
[root@TY-SMTEST1192 ~]# passwd git<br/>

第三步，【客户端】创建密钥：<br/>
$ ssh-keygen -t rsa<br/>
Enter file in which to save the key (/c/Users/sXXX/.ssh/id_rsa): #可默认<br/>
Enter passphrase (empty for no passphrase): #可为空<br/>
$ cat .ssh/id_rsa.pub<br/>

 

 

注-收集所有需要登录的用户的公钥，就是他们自己的id_rsa.pub公钥文件，导入到/home/git/.ssh/authorized_keys文件里，一行一个。<br/>

第四步，【服务器端】创建并初始化Git仓库：<br/>
#创建：<br/>
[root@TY-SMTEST1192 ~]# mkdir -pv /data/git/gitbase.git<br/>
mkdir: created directory `/data/git'<br/>
mkdir: created directory `/data/git/gitbase.git'<br/>

#初始化：<br/>
[root@TY-SMTEST1192 ~]# git init --bare /data/git/gitbase.git<br/>
Initialized empty Git repository in /data/git/gitbase.git/<br/>

#修改仓库所有者为git用户：<br/>
[root@TY-SMTEST1192 ~]# cd /data/git/<br/>
[root@TY-SMTEST1192 git]# chown -R git:git gitbase.git/<br/>

第五步，【服务器端】设置：<br/>
#以下3行去掉注释：<br/>
[root@TY-SMTEST1192 ~]# vi /etc/ssh/sshd_config   <br/>
RSAAuthentication yes<br/>
PubkeyAuthentication yes<br/>
AuthorizedKeysFile      .ssh/authorized_keys<br/>
#重启sshd服务：<br/>
[root@TY-SMTEST1192 ~]# /etc/rc.d/init.d/sshd restart<br/>
Stopping sshd:                                             [  OK  ]<br/>
Starting sshd:                                             [  OK  ]<br/>
#在git用户的主目录下创建存放客户端密钥的文件夹：<br/>
[root@TY-SMTEST1192 ~]# mkdir -pv /home/git/.ssh<br/>
mkdir: created directory `/home/git/.ssh'<br/>
[root@TY-SMTEST1192 ~]# ls -al /home/git/<br/>
total 32<br/>
drwx------  4 git  git  4096 Jun 24 14:46 .<br/>
drwxr-xr-x. 5 root root 4096 Jun 22 17:17 ..<br/>
-rw-------  1 git  git    13 Jun 22 11:18 .bash_history<br/>
-rw-r--r--  1 git  git    18 Jan 16  2015 .bash_logout<br/>
-rw-r--r--  1 git  git   176 Jan 16  2015 .bash_profile<br/>
-rw-r--r--  1 git  git   124 Jan 16  2015 .bashrc<br/>
drwxr-xr-x  2 git  git  4096 Jul 14  2010 .gnome2<br/>
drwxr-xr-x  2 root root 4096 Jun 24 14:46 .ssh<br/>
#修改.ssh目录所有者为git用户：<br/>
[root@TY-SMTEST1192 ~]# chown -R git:git /home/git/.ssh<br/>
[root@TY-SMTEST1192 ~]# ls -al /home/git/<br/>
drwxr-xr-x  2 git  git  4096 Jun 24 14:46 .ssh<br/>

第六步，【客户端】上传需要访问Git仓库的用户公钥：<br/>
$ ssh git@10.76.16.187 'cat >> .ssh/authorized_keys' < ~/.ssh/id_rsa.pub<br/>
git@10.76.16.187's password:123456<br/>
 

第七步，【服务器端】查看：<br/>
[root@TY-SMTEST1192 ~]# ls -al /home/git/.ssh/<br/>
-rw-rw-r-- 1 git git  403 Jun 24 15:19 authorized_keys<br/>
[root@TY-SMTEST1192 ~]# cat  /home/git/.ssh/authorized_keys <br/>
 
<br/>
第八步，【服务器端】修改存放公钥文件夹权限：<br/>
root@TY-SMTEST1192 ~]# chmod 700  /home/git/<br/>
[root@TY-SMTEST1192 ~]# chmod 700  /home/git/.ssh/<br/>
[root@TY-SMTEST1192 ~]# chmod 644  /home/git/.ssh/authorized_keys<br/>

第九步，【服务器端】复制客户端的私钥到以下目录：<br/>
[root@TY-SMTEST1192 ~]# cp -rf /home/id_rsa  /home/git/.ssh/<br/>
-rw-r--r-- 1 root root 1766 Jun 24 19:45 id_rsa<br/>
[root@TY-SMTEST1192 ~]# chown -R git:git /home/git/.ssh/id_rsa <br/>
[root@TY-SMTEST1192 ~]# chmod 600  /home/git/.ssh/id_rsa <br/>

第十步，【服务器端】禁用shell登录：<br/>
[root@TY-SMTEST1192 ~]# vi /etc/passwd<br/>
git:x:501:503::/home/git:/usr/bin/git-shell<br/>
注-git用户可以正常通过ssh使用git，但无法登录shell，因为我们为git用户指定的git-shell每次一登录就自动退出。<br/>

第十一步，【服务器端】禁用selinux和iptables：<br/>
[root@TY-SMTEST1192 ~]# setenforce 0<br/>

六、【客户端】克隆clone远程仓库：<br/>
$ git clone git@10.76.16.187:/data/git/gitbase.git<br/>
Cloning into 'gitbase'...<br/>
Enter passphrase for key '/c/Users/s7653119/.ssh/id_rsa': iop890.<br/>
git@10.76.16.187's password: 123456<br/>
warning: You appear to have cloned an empty repository.<br/>
其中git用户名，10.76.16.187服务器，/data/git/gitbase.git是仓库路径。<br/>
 

七、【客户端】下载pull- fetch操作<br/>



八、【客户端】上传push<br/>



九、【服务器端】合并pull - merge<br/>

十、Gitosis来管理公钥：<br/>

十一、用Gitolite像SVN那样变态地控制权限：<br/>


十二、如何搭建可用浏览器访问的git服务器：<br/>










