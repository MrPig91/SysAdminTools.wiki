# Remove-RemoteDesktopUser
## SYNOPSIS
This function will remove a user from the "Remote Desktop Users" group from a remote machine.
## SYNTAX
```powershell
Remove-RemoteDesktopUser [-ComputerName] <String> [-SamAccountName] <String> [[-Domain] <String>] [[-Protocol] <String>] [<CommonParameters>]
```
## DESCRIPTION
This function will remove a user from the "Remote Desktop Users" group from a remote machine.
## PARAMETERS
### -ComputerName &lt;String&gt;

```
Required?                    true
Position?                    1
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -SamAccountName &lt;String&gt;

```
Required?                    true
Position?                    2
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -Domain &lt;String&gt;

```
Required?                    false
Position?                    3
Default value                $ENV:USERDOMAIN
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -Protocol &lt;String&gt;

```
Required?                    false
Position?                    4
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
## INPUTS
[String]
## OUTPUTS
[PSCustomObject]
## NOTES
Requires Admin.
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\> Remove-RemoteDesktopUser -ComputerName mrpig -SamAccountName mrpig

ComputerName   SamAccountName   UserRemoved
------------   --------------   -----------
pancake-3      mrpig            True

In this example the user account mrpig is removed from the "Remote Desktop Users" group on the computer mrpig.
```
 ### EXAMPLE 2
```powershell
PS C:\> Get-sysLocalGroupMember -ComputerName pancake-3 -GroupName "Remote Desktop Users" -Protocol Dcom

GroupName            Member         ComputerName
---------            ------         ------------
Remote Desktop Users {mrpig, mrpig} pancake-3

PS C:\> Remove-RemoteDesktopUser -ComputerName pancake-3 -SamAccountName mrpig -Protocol Dcom

ComputerName SamAccountName UserDomain UserRemoved
------------ -------------- ---------- -----------
pancake-3    mrpig          CLEVELAND         True

Remove-RemoteDesktopUser -ComputerName pancake-3 -SamAccountName mrpig -Protocol Dcom -Domain pancake-3

ComputerName SamAccountName UserDomain UserRemoved
------------ -------------- ---------- -----------
pancake-3    mrpig          pancake-3         True

This example should show you full functionality of the command. The first command grabs the current users of the "Remote Desktop Users" group on pancake-3.
We can see that there are 2 mrpig accounts in that group, we could expand the Member property to see one is domain mrpig account and the other is local mrpig account.
The second command removes the domain mrpig account, it does this because the default value of the domain paramter is the current user's domain.
The third command specifies the pancake-3 as the domain to target the pancake-3\mrpig account to remove.
```

