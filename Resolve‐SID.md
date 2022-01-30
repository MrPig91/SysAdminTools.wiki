# Resolve-SID
## SYNOPSIS
This function will match a SID to a user account (either local or domain).
## SYNTAX
```powershell
Resolve-SID [-SID] <String> [[-ComputerName] <String>] [<CommonParameters>]
```
## DESCRIPTION
This function will match a SID to a user account that could be either a local account or domain.
If the account is local to the computer then you may need to specify the ComputerName for which the account would exist on.
This function is mostly used as helper function when working with objects that only return SIDs and not usernames.
## PARAMETERS
### -SID &lt;String&gt;
This is the SID string you want to resolve. Sometimes SID properties contain objects rather than strings(e.g. the output from Get-ADUser), so be careful when piping the SID property.
```
Required?                    true
Position?                    1
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -ComputerName &lt;String&gt;
If the SID is a domain account then any domain joined computers should be able to resolve the SID. However, if the SID comes from a local account on a computer, then you will need specify that computer's name.
```
Required?                    false
Position?                    2
Default value                $env:COMPUTERNAME
Accept pipeline input?       true (ByValue, ByPropertyName)
Accept wildcard characters?  false
```
## INPUTS
[string]
    SID - the SID string
## OUTPUTS
[Win32_SID]
## NOTES
Requires admin when
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\> Get-CimInstance -ClassName Win32_UserProfile -ComputerName mrpig-computer  | select @{n="UserName";e={($_ | Resolve-SID).AccountName}},localPath,LastUseTime

UserName         localPath                                 LastUseTime
--------         ---------                                 -----------
Administrator    C:\Users\Administrator                    10/19/2021 8:08:50 AM
tempadmin        C:\Users\tempadmin                        10/19/2021 8:08:50 AM                10/28/2021 11:19:49 AM
mrpig            C:\Users\mrpig                        10/28/2021 11:19:49 AM
...

This example grabs the UserProfiles from the win32_UserProfile WMI Class, however this class does not provide the acutal username for these profiles and only the SID. So we create a custom property called UserName and use the Resolve-SID to populate it.

Notice that we pipe the pipeline object into Resolve-SID so that it receives both the SID and PSComputerName property in order for it resolve the local SID on mrpig-computer.
```

