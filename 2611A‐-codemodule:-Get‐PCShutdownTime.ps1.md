```powershell
process {
$ary = Get-EventLog -LogName System -Source "Eventlog"| Where {($_.EventID -eq 6006) -and ($_.TimeWritten -gt (get-date).AddDays(-3))}

return $ary[0].TimeWritten.ToString("yy-MM-dd HH:mm")
}
```

```cmd
PS C:\Users\sakai> Get-EventLog -LogName System -Source "Eventlog"| Where {($_.EventID -eq 6006) -and ($_.TimeWritten -gt (get-date).AddDays(-3))}

   Index Time          EntryType   Source                 InstanceID Message
   ----- ----          ---------   ------                 ---------- -------
  113891 Nov 02 18:35  Information EventLog               2147489654 The Event log service was stopped.
  113519 Nov 02 17:50  Information EventLog               2147489654 The Event log service was stopped.
  113363 Nov 02 17:10  Information EventLog               2147489654 The Event log service was stopped.
  113154 Nov 02 16:56  Information EventLog               2147489654 The Event log service was stopped.
  112998 Nov 02 16:48  Information EventLog               2147489654 The Event log service was stopped.
  112780 Nov 02 16:31  Information EventLog               2147489654 The Event log service was stopped.
  112574 Nov 02 09:12  Information EventLog               2147489654 The Event log service was stopped.
  112426 Nov 02 09:10  Information EventLog               2147489654 The Event log service was stopped.
  112195 Nov 02 06:56  Information EventLog               2147489654 The Event log service was stopped.
  111832 Nov 01 17:54  Information EventLog               2147489654 The Event log service was stopped.
  111659 Nov 01 17:43  Information EventLog               2147489654 The Event log service was stopped.
```

```cmd
PS C:\Users\sakai> process {
>> $ary = Get-EventLog -LogName System -Source "Eventlog"| Where {($_.EventID -eq 6006) -and ($_.TimeWritten -gt (get-date).AddDays(-3))}
>>
>> return $ary[0].TimeWritten.ToString("yy-MM-dd HH:mm")
>> }
26-11-02 18:35
```