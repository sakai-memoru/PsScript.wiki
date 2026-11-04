# 2611A- Powershell Workspace

## Location

```cmd

PS C:\Users\sakai> $Env:WORK_DIR
g:\workspace\26

PS C:\Users\sakai> cd $Env:WORK_DIR

    Directory: G:\workspace\26


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----          11/04/26     17:05                AhkScript
d-----          11/04/26     17:27                PsScript
-a----          11/04/26     17:03             83 README.md


PS G:\workspace\26> cd .\PsScript\
```

## Env:

```cmd
PS C:\Users\sakai> dir Env:

Name                           Value
----                           -----
ALLUSERSPROFILE                C:\ProgramData
APPDATA                        C:\Users\sakai\AppData\Roaming
ChocolateyInstall              C:\ProgramData\chocolatey
ChocolateyLastPathUpdate       134091552070329717
CommonProgramFiles             C:\Program Files\Common Files
CommonProgramFiles(x86)        C:\Program Files (x86)\Common Files
CommonProgramW6432             C:\Program Files\Common Files
COMPUTERNAME                   DESKTOP-MINIBOO
ComSpec                        C:\WINDOWS\system32\cmd.exe
DriverData                     C:\Windows\System32\Drivers\DriverData
HOMEDRIVE                      C:
HOMEPATH                       \Users\sakai
LOCALAPPDATA                   C:\Users\sakai\AppData\Local
LOGONSERVER                    \\DESKTOP-MINIBOO
NODE_ID                        CHU
NUMBER_OF_PROCESSORS           4
OneDrive                       C:\Users\sakai\OneDrive
OneDriveConsumer               C:\Users\sakai\OneDrive
OS                             Windows_NT
Path                           C:\WINDOWS\system32;C:\WINDOWS;C:\WINDOWS\System32\Wbem;C:\WINDOWS\System32\WindowsPo...
PATHEXT                        .COM;.EXE;.BAT;.CMD;.VBS;.VBE;.JS;.JSE;.WSF;.WSH;.MSC;.CPL
PROCESSOR_ARCHITECTURE         AMD64
PROCESSOR_IDENTIFIER           Intel64 Family 6 Model 156 Stepping 0, GenuineIntel
PROCESSOR_LEVEL                6
PROCESSOR_REVISION             9c00
ProgramData                    C:\ProgramData
ProgramFiles                   C:\Program Files
ProgramFiles(x86)              C:\Program Files (x86)
ProgramW6432                   C:\Program Files
PSModulePath                   C:\Users\sakai\OneDrive\Documents\WindowsPowerShell\Modules;C:\Program Files\WindowsP...
PUBLIC                         C:\Users\Public
SESSIONNAME                    Console
SystemDrive                    C:
SystemRoot                     C:\WINDOWS
TEMP                           C:\Users\sakai\AppData\Local\Temp
TMP                            C:\Users\sakai\AppData\Local\Temp
USERDOMAIN                     DESKTOP-MINIBOO
USERDOMAIN_ROAMINGPROFILE      DESKTOP-MINIBOO
USERNAME                       sakai
USERPROFILE                    C:\Users\sakai
windir                         C:\WINDOWS
WORK_DIR                       g:\workspace\26
WSLENV                         WT_SESSION:WT_PROFILE_ID:
WT_PROFILE_ID                  {61c54bbd-c2c6-5271-96e7-009a87ff44bf}
WT_SESSION                     48b
```

## $Env:Path

```cmd
PS C:\Users\sakai> $Env:Path -split ';' | out-string -Stream | select-string power

C:\WINDOWS\System32\WindowsPowerShell\v1.0\
C:\Users\sakai\Documents\WindowsPowerShell
C:\Users\sakai\AppData\Local\PowerToys\DSCModules\
C:\Users\sakai\AppData\Local\PowerToys\bin\
C:\Users\sakai\OneDrive\Documents\WindowsPowerShell
```