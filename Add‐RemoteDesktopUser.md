# Add-RemoteDesktopUser
## SYNOPSIS
Adds a user that is currently in AD to a computer's "Remote Desktop Users" group.
## SYNTAX
```powershell
Add-RemoteDesktopUser [-ComputerName] <String> [-SamAccountName] <String> [-Domain <String>] [<CommonParameters>]
```
## DESCRIPTION
Adds a user that is currently in AD to a computer's "Remote Desktop Users" group.
## PARAMETERS
### -ComputerName &lt;String&gt;

```
Required?                    true
Position?                    1
Default value
Accept pipeline input?       true (ByValue, ByPropertyName)
Accept wildcard characters?  false
```
 ### -SamAccountName &lt;String&gt;

```
Required?                    true
Position?                    2
Default value
Accept pipeline input?       true (ByPropertyName)
Accept wildcard characters?  false
```
 ### -Domain &lt;String&gt;

```
Required?                    false
Position?                    named
Default value                $ENV:USERDOMAIN
Accept pipeline input?       false
Accept wildcard characters?  false
```
## INPUTS
[String] ComputerName
[String] SamAccountName
## OUTPUTS
[PSCUSTOMOBJECT]
## NOTES
Requires admin.
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\WINDOWS\system32> Add-RemoteDesktopUser -ComputerName pancake-3 -SamAccountName mrpig

ComputerName SamAccountName   UserAdded
------------ --------------   ---------
pancake-3    mrpig            True

This examples adds the user "mrpig" to the computer pancake-3.
```

