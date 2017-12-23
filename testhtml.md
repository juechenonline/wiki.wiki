$path = "F:\report.hta"
 
$beginning = {
 @'
    <html>
    <head>
    <title>Report</title>
    <STYLE type="text/css">
        h1 {font-family:SegoeUI, sans-serif; font-size:20}
        th {font-family:SegoeUI, sans-serif; font-size:15}
        td {font-family:Consolas, sans-serif; font-size:12}
 
    </STYLE>
 
    </head>
    <image src="http://www.yourcompany.com/yourlogo.gif" />
    <h1>System Report</h1>
    <table>
    <tr><th>区域</th><th>Order</th><th>IP Address</th><th>分配日期</th><th>最近在线时间</th><th>距今连续失败天数</th><th>最近ping时间</th></tr>
'@
}
 
$process = {
    $status = $_.pings_list.Item.ip_address
    $name = $_.pings_list.Item.__failed
    for($i=0;$i -le ($status.Count-1);$i++){
    
        '<tr>'
        '<td bgcolor="#00FF00">{0}</td>' -f $status[$i]
        '<td bgcolor="#00FF00">{0}</td>' -f $name[$i]
        '</tr>'
   }
}
 
 
$end = {
@'
    </table>
    </html>
    </body>
'@
 
 
}
 $xml = [xml](Get-Content F:\20171221.xml -Encoding utf8)
 $xml | ForEach-Object -Begin $beginning -Process $process -End $end |Out-File -FilePath $path -Encoding utf8

#$xml.pings_list.Item.ip_address
#$all_status=$xml.pings_list.Item.__failed