【设置Eclipse Version: Neon.3 Release (4.6.3)的编码】
 
1..打开Eclipse，Edit - - set Encoding - - UTF-8。

2..设置工作空间编码：窗口->首选项->工作空间->UTF-8

3..设置编辑器编码：窗口->首选项->编辑器->文本编辑器->拼写->UTF-8

4..设置配置编码：打开eclipse安装目录->eclipse.ini，末行加上   -Dfile.encoding=UTF-8

5..修改python文件编码：在py文件首行加上#coding=utf-8，一定要在首行才可以