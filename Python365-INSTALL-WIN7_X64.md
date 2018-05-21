环境：Win7 X64
-----

1.下载python安装包
-----
 - https://www.python.org/downloads/
 - https://www.python.org/downloads/release/python-365/
 - https://www.python.org/ftp/python/3.6.5/
 - https://pypi.doubanio.com/simple/
 - https://pypi.org/search/
 - 下载Windows x86-64 executable installer属于64位

2.安装python-3.6.5-amd64.exe
------
 - 右键以管理员权限运行
 - 自定义安装，除了要下载的不勾，其他全部打勾

3.查看安装版本
 - 右键以管理员运行cmd
 - 输入以下
    C:\Windows\system32>python --version
    Python 3.6.5
 - cmd下转到python

    C:\Windows\system32>python
    Python 3.6.5 (v3.6.5:f59c0932b4, Mar 28 2018, 17:00:18) [MSC v.1900 64 bit (AMD64)] on win32
    Type "help", "copyright", "credits" or "license" for more information.
    >>>

 - 退出python

    exit()或Ctrl - Z

4.安装基本工具
------
 - pip已自带安装 - pip-10.0.1.tar.gz：安装、升级、卸载python包。直接以管理员权限运行cmd,然后进入包所在路径，直接pip install 包名 即可。
 - easy_install - ez_setup-0.9.tar.gz：安装及升级，打包及发布python包。直接以管理员权限运行cmd,然后进入包所在路径，直接easy_install 包名 即可。
 - wheel - wheel-0.31.1.tar.gz：支持.whl包安装。

5.ez安装一个包
-----
 - easy_install 包名
 - easy_install "包名 == 包的版本号"

6.ez升级包
-----
 - easy_install -U "包名 >= 包的版本号"

7.pip安装包
-----
 - pip install 包名
 - pip install 包名 == 包的版本号

8.pip升级包 (如果不提供version号，升级到最新版本）
-----
 - pip install --upgrade 包名 >= 包的版本号

9.pip删除包
-----
 - pip uninstall  包名

10.python安装包
------
 - 需要先解压包，然后以管理员权限运行CMD界面，并进入存放setup.py的目录中，输入命令：python setup.py install ，开始安装。