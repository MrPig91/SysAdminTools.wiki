# Get-LoggedInUser
## SYNOPSIS
This function gets the current user sesions on a remote or local computer.
## SYNTAX
```powershell
Get-LoggedInUser [[-ComputerName] <String[]>] [<CommonParameters>]
```
## DESCRIPTION
This function uses quser.exe to get the current user sessions from a remote or local computer.
## PARAMETERS
### -ComputerName &lt;String[]&gt;
Use this paramter to specify the computer you want to run the command aganist using its name or IPAddress.
```
Required?                    false
Position?                    1
Default value                $ENV:ComputerName
Accept pipeline input?       true (ByValue, ByPropertyName)
Accept wildcard characters?  false
```
## INPUTS
System.String
    You can pipe a string that contains the computer name.
## OUTPUTS
AdminTools.LoggedInuser
    Outputs a custom powershell object
## NOTES
Requires Admin
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\> Get-LoggedInUser

ComputerName    UserName ID SessionType State  ScreenLocked IdleTime
------------    -------- -- ----------- -----  ------------ --------
DESKTOP-D7FU4K5 pwsh.cc  1  DirectLogon Active False        0

This examples gets the logged in users of the local computer.
```
 ### EXAMPLE 2
```powershell
PS >  Get-LoggedInUser -ComputerName $env:COMPUTERNAME,dc01v

ComputerName    UserName      ID SessionType State  ScreenLocked IdleTime
------------    --------      -- ----------- -----  ------------ --------
DESKTOP-D7FU4K5 pwsh.cc       1  DirectLogon Active False        0
dc01v           administrator 1  DirectLogon Active False        0

This example gets the currently logged on users for the local computer and a remote computer called dc01v.
```

