
# 创建Excel 应用程序对象
$xl = New-object -comobject Excel.Application

# 显示Excel软件的主界面窗口
$xl.visible = $true

# 打开一个Excel文档
$wb = $xl.workbooks.open("F:\SIP\Static_ip20171223 test.xlsx")

#如何更改活动单元格的值？(活动单元格，也就是当前处于选中状态，我们可以对其进行操作的单元格)
#$xl.ActiveCell.Value2 = "x"

#如何更改某个具体单元格的值?
#$exl.activesheet.cells.item(3,1).value2=”上海”
#$exl.cells.item(2,1).value2=”南京”
#$exl.ActiveSheet.Range("B1").Value2 = "背景"

################################
#获得excel文件的名称

$wb.Name

$xl.activeWorkBook.name
###################################
$xl_IP = New-Object System.Collections.ArrayList
$xl_ADT = New-Object System.Collections.ArrayList
$xl_OS =  New-Object System.Collections.ArrayList
$xl_LODT = New-Object System.Collections.ArrayList
$xl_FC =  New-Object System.Collections.ArrayList

#通过行号，列号来枚举相应的所有单元格的值

$ws = $wb.Worksheets.Item(1)
$ds =Get-Date
#设置前11行，每行第一个单元格的值为1–〉11
for ($row = 2; $row -le 3243; $row++)
{
    #$ws.Cells.Item($row,1) = $row
    Write-Host "-------1111-------" -fore Green
$xl_IP.Add($ws.Cells.Item($row,3).Text)
$xl_ADT.Add($ws.Cells.Item($row,4).Text)
$xl_OS.Add($ws.Cells.Item($row,5).Text)
$xl_LODT.Add($ws.Cells.Item($row,6).Text)
$xl_FC.Add($ws.Cells.Item($row,7).Text)

}
$ds
Get-Date
Write-Host "--------------" -fore Green
#$xl_IP.count
Write-Host "--------------" -fore Green


#获取excel表单元格的数据
$ws.Cells.Item(2,3).Text
#下面这句用来关闭office中的一些提示确认框，否则会弹出一些对话框让你确认
$xl.DisplayAlerts = $False
#使用excel应用程序的Saveas来保存更改后的文档
#$wb.SaveAs("C:\Scripts\Get_Process.xls")
$xl.Save()
$xl.Quit()

##################################################################################################################

"<?xml version=`"1.0`" ?>" > F:\20171223.XML
"<pings_list>" >> F:\20171223.XML
for($i=0;$i -le 10;$i++){
"<item>"  >> F:\20171223.XML

("<location>A05</location>") >> F:\20171223.XML

("<order>" + $i + "</order>") >> F:\20171223.XML

"<ip_address>10.76.96.51</ip_address>" >> F:\20171223.XML

"<assign_DT></assign_DT>" >> F:\20171223.XML

"<latest_onlie_DT></latest_onlie_DT>" >> F:\20171223.XML

"<failed_count>0</failed_count>" >> F:\20171223.XML

"<ping_DT></ping_DT>" >> F:\20171223.XML
"</item>" >> F:\20171223.XML
}

"</pings_list>" >> F:\20171223.XML