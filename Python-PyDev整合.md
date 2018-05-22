	#Python3.6
	
	环境
	------
		jdk-8u131-windows-x64
		添加系统环境变量
		JAVA_HOME=C:\Program Files\Java\jdk1.8.0_131
		CLASSPATH=.;%JAVA_HOME%\lib;%JAVA_HOME%\lib\tools.jar;
		Path=%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin;
		
	测试
	------
		admin 运行 cmd
		C:\Windows\system32>java
		C:\Windows\system32>javac
		C:\Windows\system32>java -version
	
	Eclipse + PyDev
	------	
		python3.6
		Eclipse Java EE IDE for Web Developers
		Version: Neon.3 Release (4.6.3)
		Build id: 20170314-1500
		PyDev 5.7.0
	
	Eclipse整合PyDev
	------
		把PyDev包下的features和plugins复制到Eclipse对应文件夹下
	
		运行Eclipse
		windows->preferences->PyDev->Interpreters->Python Interpreter。
	
		New一个Python解释器。
		名称：ptyhon3.6
		路径：C:\Tim730\python27\python.exe
	
	Eclipse编码设置 UTF-8
	------
		
		eclipse.ini 配置文件中追加 -Dfile.encoding=UTF-8
		
		Edit->Set Encoding
		
		windows->preferences->General->Workspace的Text file encoding
		
		windows->preferences->General->Editors->Text Editors->Spelling的Encoding
		
		在.py文件中的首行，追加 #coding=UTF-8 或 # -*- coding:utf-8 -*-
		
	Eclipse字体设置
	------
		windows->preferences->General->Appearance->Colors and Fonts->Basic->Text Font->Edit->18
	
	创建Python项目
	-------
		File->New->Project->选PyDev下的PyDev Project
		Grammer Version和Interpreter选相应的版本
		选中“Create default src folder and add it to the PYTHONPATH”复选框，Finish。
		右键单击 src，选择 New->Pydev Package，输入 Package 名称并单击 Finish，Python 包就创建好了，此时，自动生成__init__.py 文件，该文件不包含任何内容。
		
	__init__.py的作用
	------
		用来初始化模块。
		把所在目录当作一个package处理。
		from-import 语句导入子包时需要用到它。 如果没有用到, 它可以是空文件。
	
	创建程序文件.py
	------
		在包名上，右键New->PyDev Module，随便写个名字，Finish。
	
	如何创建多级的PyDev Package？
	
	
	单引号和双引号
	
	如字符串太长，可分成几行，且要在每行添加反斜杠\(连接符）
	------
		s1= "hello,\
		world.\
		gfd"
		s1="hello world 'xxx' myfile"
		
		
	三引号
	------
		如字符串太长，可分成几行，且还可以写注释
		s3 = """hello,  #hoho, this is hello, 在3个双引号的字符串内可以有注释哦
		world,          #hoho, this is world
		hahaha."""
		
		
	交互式运行
	------
		Sublime Text或Notepad++编写python程序，并保存成*.py
		运行CMD，切换到.py文件所在目录，输入 python *.py
		退出为exit()
		如要修改默认的python版本，请移动系统环境变量的顺序
	
	
	
	
	
	标准输入与输出
	------
		input()
		myname=input('Please enter your name:')
		print('hello,',myname)
		print()
		print('my1','my2','my3')
		
		
	注释
	------
		单行注释：以#号开头
		多行注释：三个单引号 ''' abc'''
	
	注意事项
	------
		大小写敏感
		
		代码块以：结尾
			if a>0:  #以缩进方式,并以：表示代码块
			print('我是100，比0大')
			else:
			print('我比0小')
			
		以缩进编写，4个空格
	
	
	数据类型和变量
	------