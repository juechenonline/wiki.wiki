【参考资料】

##SharePoint 2013 新建网站集图解

进入管理中心，点击应用程序管理，配置备用访问映射。


【MOSS之注意事项】

• 環境：
         一台WS2012R2 Standard （GUI）

         MSSQL2014

         SharePoint2013 SP1 非試用版


• 服務器加域

• 打補丁（把高於.NET4.5的補丁先去掉，否則安裝SP無法識別）

• 使用administrators群組成員安裝所有服務，且密码最好不要更改，否则有些操作会报错，如打开SP管理中心时报HTTP 503错误或者用PS命令创建站点时，报XXX\securitytoken.SVC...:解决方法（有遗漏，往下看新解法）：打开IIS - 应用程序池 - 选择某个 - 高级选项 - 修改下对应的账户密码 - 重启服务。

• 在新增角色處安裝.NET 3.5（安裝源為系統鏡像）

• 關閉防火墻

• 安裝MSSQL2014（添加當前用戶；安全性建議，不同功能服務配不同用戶）

【SP安裝前提條件】



• 需要SP的安裝序列號

• Microsoft .NET Framework 4.5

• Windows Management Framework 3.0

• 應用程式伺服器角色、網頁伺服器 (IIS) 角色

• Microsoft SQL Server 2008 R2 SP1 Native Client

• Windows Identity Foundation (KB974405)

• Microsoft Sync Framework Runtime v1.0 SP1 (x64)

• Windows Server AppFabric（需要命令行安裝 WinXXX_x64.exe /i CacheClient,CachingService,CacheAdmin /gac）

• Microsoft Identity Extensions

• Microsoft 資訊保護與控管用戶端

• Microsoft WCF Data Services 5.0

• 適用於 Windows Server 的 Microsoft AppFabric 1.1 累計更新套件 1 (KB2671763)

檢測預安裝環境：
          運行SP安裝鏡像里的prerequisiteinstaller.exe程序，通過即可安裝SP。

【文件馆创建】

注意事項：

• 2種方式創建文件館：GUI（某站/A部或某站/ B部）和PS命令行（可自定義主機頭）

• PS > Add-PSSnapin microsoft.sharepoint.powershell        #添加SP模塊#

• PS > New-SPSite http://www.helloworld:45678  -OwnerAlias "域名\创建者账号" -HostHeaderWebApplication http://192.168.1.2:45678 -Name “namemean” -Template “STS#0” -ContentDatabase WSS_Content_888        #非默認80端口，需要指明；且需提前建好數據庫#

• 创建数据库：打开SP管理中心 - 应用程序管理 - 管理内容资料库 - 新增内容资料库 - 修改资料库名称：WSS_Content_9527 - 其他默认 - 确认。

• DNS中需要配置A記錄，以告知域名與IP之間的對應關係

• 在AD中的SPGroup/HBC/對應的部門OU下，創建讀寫分離權限群組


【文件館权限分配】

详见手机20170710 12:00图片

【修改密码导致不同步异常处理】

HTTP503错误 或 PS命令行创建网站报错 或 图形界面创建网站报错等。

解决方法一：<br />
PS> Set-SPManagedAccount -UseExistingPassword  -Identity 域名\工号<br />

接着，重启IIS。<br />

解决方法二，官方的配置自动更改密码设置：<br />
【参考资料】<br />
https://technet.microsoft.com/zh-cn/library/cc262502.aspx<br />
https://technet.microsoft.com/zh-cn/library/ff724280.aspx<br />

