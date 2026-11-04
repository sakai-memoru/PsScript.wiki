```powershell
#process {

$bootDtm = Get-ComputerInfo -Property OSLastBootUpTime
$bootDtm.OSLastBootUpTime.ToString("yy-MM-dd HH:mm")

#return $bootDtm.OSLastBootUpTime.ToString("yy-MM-dd HH:mm")
#}
```