【1..挂载系统安装用的镜像】

【2..admin/CMD】

dism /online /enable-feature /featurename:netfx3 /All /LimitAccess /Source:D:\sources\sxs

【3..查看】

打开或关闭Windows功能。


[卸载onedrive]

http://www.downza.cn/edu/34983.html


2、完全清理app

Get-AppxPackage -AllUsers | ? {$_.InstallLocation -like "*WindowsApps*"} | ft PackageFullName

Get-AppxPackage -AllUsers | ? {$_.InstallLocation -like "*WindowsApps*"} | Remove-AppxPackage

或

Get-AppxPackage -AllUsers | Remove-AppxPackage

Get-AppXProvisionedPackage -online | Remove-AppxProvisionedPackage–online