## Powershell Script Root

```cmd
PS G:\workspace\26\PsScript> dir variable:

Name                           Value
----                           -----
$                              .\PsScript\
?                              True
^                              cd
args                           {}
ChocolateyProfile              C:\ProgramData\chocolatey\helpers\chocolateyProfile.psm1
ChocolateyTabSettings          @{AllCommands=False}
ConfirmPreference              High
ConsoleFileName
DebugPreference                SilentlyContinue
Error                          {}
ErrorActionPreference          Continue
 :
 :
PSEmailServer
PSHOME                         C:\Windows\System32\WindowsPowerShell\v1.0
PSScriptRoot                   C:\Users\sakai\OneDrive\Documents\WindowsPowerShell
PSSessionApplicationName       wsman
PSSessionConfigurationName     http://schemas.microsoft.com/powershell/Microsoft.PowerShell
PSSessionOption                System.Management.Automation.Remoting.PSSessionOption
PSUICulture                    en-US
PSVersionTable                 {PSVersion, PSEdition, PSCompatibleVersions, BuildVersion...}
PWD                            G:\workspace\26\PsScript
ShellId                        Microsoft.PowerShell
StackTrace
true                           True
VerbosePreference              SilentlyContinue
WarningPreference              Continue
WhatIfPreference               False

```

```powershell
PS G:\workspace\26\PsScript> (dir Variable:) | out-string -Stream | select-string PSScript

$                              PSScript
PSScriptRoot                   C:\Users\sakai\OneDrive\Documents\Windows...
PWD                            G:\workspace\26\PsScript


```

> [!NOTE]
> `$Variable:PSScriptRoot` は、実行時設定される変数値のよう。
> より、`PSScriptRoot`は、`$PROFILE`の Parent Directoryとして取得すると良い。

## PROFILE

```cmd
PS G:\workspace\26\PsScript> $PROFILE
C:\Users\sakai\OneDrive\Documents\WindowsPowerShell\Microsoft.PowerShell_profile.ps1

PS G:\workspace\26\PsScript> split-path $PROFILE -Parent
C:\Users\sakai\OneDrive\Documents\WindowsPowerShell
```
