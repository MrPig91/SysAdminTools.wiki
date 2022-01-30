# Get-PendingRebootStatus
## SYNOPSIS
This function searches for any operations that awaiting a system reboot.
## SYNTAX
```powershell
Get-PendingRebootStatus [[-Computername] <String[]>] [<CommonParameters>]
```
## DESCRIPTION
This function searches the Windows registry for any operations that require a system reboot, most importantly a Windows update.
## PARAMETERS
### -Computername &lt;String[]&gt;

```
Required?                    false
Position?                    1
Default value                $env:COMPUTERNAME
Accept pipeline input?       true (ByValue, ByPropertyName)
Accept wildcard characters?  false
```
## INPUTS
[string[]] ComputerName
## OUTPUTS
PSCustomObject
## NOTES
Uses CimClass StdRegProv to grab registry information.
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\> Get-PendingRebootStatus

ComputerName    PendingReboot PendingRebootReasons
------------    ------------- --------------------
DESKTOP-RFR3S01          True {FileRename}

This example grabs the local computers pending reboot status. Currently it is only waiting on a file rename which is urgent.
```

