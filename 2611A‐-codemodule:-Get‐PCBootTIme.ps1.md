## Script snippet

```powershell
#process {

$bootDtm = Get-ComputerInfo -Property OSLastBootUpTime
$bootDtm.OSLastBootUpTime.ToString("yy-MM-dd HH:mm")

#return $bootDtm.OSLastBootUpTime.ToString("yy-MM-dd HH:mm")
#}
```

```cmd
PS C:\Users\sakai> Get-ComputerInfo -Property oslastbootuptime

OsLastBootUpTime
----------------
11/02/26 18:36:09
```