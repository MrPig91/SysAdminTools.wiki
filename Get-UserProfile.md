# Get-UserProfile
## SYNOPSIS
This will grab all user profiles found on a local or remote computer (by default it ignores special profiles).

## SYNTAX
```powershell
Get-UserProfile [[-ComputerName] <String[]>] [-IncludeSpecialAccounts] [-StaleUsersOnly] [<CommonParameters>]
```

## DESCRIPTION
This will grab all user profiles found on a local or remote computer (by default it ignores special profiles). It will resolve the SID to find the
user account associated with the profile (whether local account or domain account). You can use StaleUsersOnly to only grab accounts that are no longer part of the domain.

## PARAMETERS
### -ComputerName &lt;String[]&gt;

```
Required?                    false
Position?                    1
Default value                $env:COMPUTERNAME
Accept pipeline input?       true (ByValue, ByPropertyName)
Accept wildcard characters?  false
```
 
### -IncludeSpecialAccounts &lt;SwitchParameter&gt;

```
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false
```
 
### -StaleUsersOnly &lt;SwitchParameter&gt;

```
Required?                    false
Position?                    named
Default value                False
Accept pipeline input?       false
Accept wildcard characters?  false
```

## INPUTS
[string[]]$ComputerName

## OUTPUTS
spz.Utility.UserProfile

## NOTES
Requires Admin if ran aganist a remote computer

## EXAMPLES
### EXAMPLE 1
```powershell
PS C:\>Get-UserProfile

ComputerName    ProfileName             AccountName             DomainName      Special Loaded LastUseTime
------------    -----------             -----------             ----------      ------- ------ -----------
DESKTOP-RFR3S01 Syrius Cleveland        Syrius Cleveland        DESKTOP-RFR3S01 False   True   9/23/2021 10:18:40 PM


This grabs all user profiles on the local computer and displays the most important information in a table.
```

 
### EXAMPLE 2
```powershell
PS C:\>Get-UserProfile -ComputerName Test01v -StaleUsersOnly

ComputerName    ProfileName   AccountName DomainName Special Loaded LastUseTime
------------    -----------   ----------- ---------- ------- ------ -----------
Test01v         testuser                            False    False  8/20/2021 11:23:48 AM


This grabs only the user profiles that have AccountName and DomainName that equal an empty string on the computer Test01v
```

 
### EXAMPLE 3
```powershell
PS C:\>Get-UserProfile -ComputerName Test01v -StaleUsersOnly | Remove-UserProfile

User profile [C:\Users\testuser] has been successfully removed from computer [Test01v]


This grabs only the user profiles that have AccountName and DomainName that equal an empty string on the computer
Test01v and pipes the results to Remove-UserProfile command which then deletes this user's profile (folder and hive registry).
```

