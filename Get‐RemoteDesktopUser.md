# Get-RemoteDesktopUser
## SYNOPSIS
Get the members of the "Remote Desktop Users" group.
## SYNTAX
```powershell
Get-RemoteDesktopUser [[-ComputerName] <String>] [<CommonParameters>]
```
## DESCRIPTION
Get the members of the "Remote Desktop Users" group.
## PARAMETERS
### -ComputerName &lt;String&gt;
This parameter specifies the name of the computer that want to get the members of the group "Remote Desktop User" for. Default value is the local computer.
```
Required?                    false
Position?                    1
Default value                $env:COMPUTERNAME
Accept pipeline input?       true (ByValue, ByPropertyName)
Accept wildcard characters?  false
```
## INPUTS
string
    ComputerName
## OUTPUTS
Output (if any)
## NOTES
General notes
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\> Get-RemoteDesktopUser

Name  Domain    MemberType
----  ------    ----------
mrpig WIN-TEST2 UserAccount

This example grabs all remote desktop users for the local computer.
```

