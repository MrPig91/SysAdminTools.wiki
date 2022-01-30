# Get-LoginEvent
## SYNOPSIS
This will grab logon events (both failed and/or successful) on a local or remote computers.
## SYNTAX
```powershell
Get-LoginEvent [[-ComputerName] <String[]>] [[-UserName] <String>] [[-StartTime] <DateTime>] [[-EndTime] <DateTime>] [[-LogonType] <String>] [[-Status] <String[]>] [[-MaxEvents] <Int32>] [<CommonParameters>]
```
## DESCRIPTION
This will grab logon events (both failed and/or successful) on a local or remote computers.
This will display information around this local attepmt as well, inclduing LogonType, UserName, Failure Reason, etc.
## PARAMETERS
### -ComputerName &lt;String[]&gt;

```
Required?                    false
Position?                    1
Default value                $env:COMPUTERNAME
Accept pipeline input?       true (ByValue, ByPropertyName)
Accept wildcard characters?  false
```
 ### -UserName &lt;String&gt;

```
Required?                    false
Position?                    2
Default value
Accept pipeline input?       true (ByPropertyName)
Accept wildcard characters?  false
```
 ### -StartTime &lt;DateTime&gt;

```
Required?                    false
Position?                    3
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -EndTime &lt;DateTime&gt;

```
Required?                    false
Position?                    4
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -LogonType &lt;String&gt;

```
Required?                    false
Position?                    5
Default value
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -Status &lt;String[]&gt;

```
Required?                    false
Position?                    6
Default value                @("Failed","Successful")
Accept pipeline input?       false
Accept wildcard characters?  false
```
 ### -MaxEvents &lt;Int32&gt;

```
Required?                    false
Position?                    7
Default value                0
Accept pipeline input?       false
Accept wildcard characters?  false
```
## INPUTS
string
    ComputerName
## OUTPUTS
SysAdminTools.LoginEvent
## NOTES
This query can take some time on remote computers. Requires admin for remote computers. Requires Powershell version 6 or higher when using the UserName parameter.
## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\> Get-LoginEvent -UserName mrpig -Status Failed

ComputerName    UserName         DomainName LogonType   IPAddress RemoteComputer  Success TimeCreated           FailureReason
------------    --------         ---------- ---------   --------- --------------  ------- -----------           -------------
test-desktop    mrpig            PIGLAND    Interactive 127.0.0.1 test-desktop    False   8/27/2021 11:08:26 AM Unknown user name or bad password.
test-desktop    mrpig            PIGLAND    Interactive 127.0.0.1 test-desktop    False   8/27/2021 11:08:20 AM Unknown user name or bad password.

This grabs all failed login attempts from the user mrpig on the local computer.
```
 ### EXAMPLE 2
```powershell
PS >  Get-LoginEvent -LogonType Interactive -ComputerName test-desktop | group username | where {$_.name -notlike "UMFD*" -and $_.name -notlike "DWM*"} | select count,Name

Count Name
----- ----
    9 mrpig
    8 mrspig

This example grabs all users who log into the computer test-desktop interactively, then filters out the windows logins UMFD and DWM. Finally it groups the users to show how many times each one logged in.
```
 ### EXAMPLE 3
```powershell
PS C:\> Get-LoginEvent -ComputerName server02v -LogonType RemoteInteractive -StartTime (get-date).AddDays(-2) -OutVariable Logins

ComputerName UserName DomainName LogonType         IPAddress    RemoteComputer Success TimeCreated          FailureReason
------------ -------- ---------- ---------         ---------    -------------- ------- -----------          -------------
server02v    admincs  PIGLAND    RemoteInteractive 10.99.120.85 server02v       True    8/31/2021 4:39:30 PM
server02v    admincs  PIGLAND    RemoteInteractive 10.99.120.85 server02v       True    8/31/2021 4:39:30 PM

This grabs all logon events on the server server02v that are of type RemoteInteractive (RDP) in the last 2 days. It also store the output in the variable Logins since the query can take some time.
```

